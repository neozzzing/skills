---
name: claude-code-omlx
description: "Run Claude Code CLI against a local OMLX instance without a proxy, bypassing the hardcoded model whitelist."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [macos, linux]
metadata:
  hermes:
    tags: [Claude-Code, OMLX, Local-LLM, CLI, Dev-Tool]
---

# Claude Code + Local OMLX

Run Claude Code (`claude`) against a local [OMLX](https://github.com/LlamaFamily/LLMifiers) instance that supports the Anthropic API, **without using any proxy** (LiteLLM, etc.).

## Why this is tricky

Claude Code's compiled binary contains a **hardcoded model whitelist** that rejects any model name not in its list (e.g. `claude-sonnet-4-6`, `claude-opus-4-7`). Two problems:

1. `ANTHROPIC_DEFAULT_SONNET_MODEL` env var alone is not enough — the CLI validates the model name **before** loading env var overrides.
2. The `/model` command inside the TUI only works **after** successful init, which never happens if the model is rejected at startup.

## The fix: model alias + wrapper script

OMLX supports **model aliasing** via its admin API. We map a whitelisted name (`claude-sonnet-4-6`) to your actual local model, then use a wrapper script that:
- Unsets default model env vars (prevents `claude-opus-4-7` from being auto-selected and rejected)
- Sets `ANTHROPIC_BASE_URL` and `ANTHROPIC_AUTH_TOKEN` to point at OMLX
- Launches Claude Code with `--model claude-sonnet-4-6`

## Setup

### 1. Configure OMLX model alias

```
curl -X PUT "http://localhost:8000/admin/api/models/<YOUR_MODEL_NAME>/settings" \
  -H "Content-Type: application/json" \
  -d '{"model_alias": "claude-sonnet-4-6"}'
```

Replace `<YOUR_MODEL_NAME>` with your actual OMLX model ID (e.g. `Qwen3.6-35B-A3B-6bit`).

Verify:
```
curl "http://localhost:8000/admin/api/global-settings" | jq '.data.local_settings.claude_code'
```

### 2. Create wrapper script

```bash
mkdir -p ~/bin

cat > ~/bin/claude << 'WRAPPER'
#!/bin/zsh
# Wrapper: Claude Code → local OMLX (no proxy)
unset ANTHROPIC_DEFAULT_OPUS_MODEL
unset ANTHROPIC_DEFAULT_SONNET_MODEL
unset ANTHROPIC_DEFAULT_HAIKU_MODEL

export ANTHROPIC_BASE_URL="http://localhost:8000"
export ANTHROPIC_AUTH_TOKEN="<YOUR_AUTH_TOKEN>"

exec /Users/neo/.hermes/node/lib/node_modules/@anthropic-ai/claude-code/node_modules/@anthropic-ai/claude-code-darwin-arm64/claude \
  --model claude-sonnet-4-6 "$@"
WRAPPER

chmod +x ~/bin/claude
```

### 3. Add to PATH

```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### 4. Update Claude Code settings (optional)

Edit `~/.claude/settings.json`:
```json
{
  "theme": "dark",
  "model": "claude-sonnet-4-6"
}
```

### 5. Verify

```bash
claude --help
# Should show: "Usage: claude [options] [command] [prompt]"
```

## Usage

Just type `claude` in any directory. It will:
1. Prompt for workspace trust on first run per directory
2. Connect to OMLX at `http://localhost:8000`
3. Present itself as "Sonnet 4.6" internally

### Non-interactive mode

```bash
claude -p "Explain what's in this file" src/main.py
```

### Direct binary invocation (alternative)

If the wrapper doesn't work in some edge case:

```bash
unset ANTHROPIC_DEFAULT_*_MODEL
ANTHROPIC_BASE_URL="http://localhost:8000" \
ANTHROPIC_AUTH_TOKEN="<TOKEN>" \
/Users/neo/.hermes/node/lib/node_modules/@anthropic-ai/claude-code/node_modules/@anthropic-ai/claude-code-darwin-arm64/claude \
  --model claude-sonnet-4-6
```

## Troubleshooting

### Error: "There's an issue with the selected model"
- Ensure `ANTHROPIC_DEFAULT_*_MODEL` env vars are **unset** — they override the `--model` flag at init
- Ensure the OMLX model alias is configured: `PUT /admin/api/models/<ID>/settings` with `model_alias: claude-sonnet-4-6`

### OMLX returns model not found
- Check `curl http://localhost:8000/models` lists the actual model
- Verify OMLX model name matches what you configured in the alias

### Claude Code hanging
- Run with `pty=true` if using Hermes terminal — Claude Code is interactive
- Check OMLX is running: `curl http://localhost:8000/health`

## Auth quirks (OMLX dual-credentials)

OMLX uses **different API keys** for its two API formats:

| Endpoint | Header | Env var | Example |
|----------|--------|---------|---------|
| Anthropic (`/v1/messages`) | `x-api-key: <token>` | `ANTHROPIC_AUTH_TOKEN` | `t-f32f839f32c14a4381e119638a9f896a` |
| OpenAI (`/v1/chat/completions`) | `Authorization: Bearer <key>` | `ANTHROPIC_API_KEY` | `8086` (from `~/.zshrc`) |

Do NOT assume the tokens are interchangeable. The Anthropic token used by the wrapper script (`ANTHROPIC_AUTH_TOKEN`) will return "Invalid API key" on the OpenAI endpoint. Conversely, the OpenAI-compatible key (`8086`) may not work on Anthropic-specific endpoints.

## Key files

| File | Purpose |
|------|---------|
| `~/bin/claude` | Wrapper script (main entry point) |
| `~/.claude/settings.json` | Claude Code session config |
| `~/.zshrc` | PATH configuration |
| OMLX admin API | Model alias configuration |

## Environment variables

| Variable | Value | Required |
|----------|-------|----------|
| `ANTHROPIC_BASE_URL` | `http://localhost:8000` | Yes |
| `ANTHROPIC_AUTH_TOKEN` | Your OMLX token | Yes |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | **unset** | Yes |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | **unset** | Yes |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | **unset** | Yes |
| `ANTHROPIC_API_KEY` | Not needed (using AUTH_TOKEN) | No |
