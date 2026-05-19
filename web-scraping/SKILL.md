---
name: web-scraping
description: "Use the browser tool to navigate, parse, and extract data from web pages. Covers form handling, dynamic content, and accessibility-tree parsing."
version: 1.0.0
author: Hermes Agent
license: MIT
---

# Web Scraping with Browser Tools

## Overview

The browser tools provide direct DOM/accessibility-tree access — no HTML parsing libraries needed. The accessibility tree already contains labels, roles, text, and interactive element refs.

## Core Tools

| Tool | Purpose |
|---|---|
| `browser_navigate(url)` | Load page. Returns compact snapshot with interactive refs. |
| `browser_snapshot(full=false)` | Get interactive elements (default). |
| `browser_snapshot(full=true)` | Get complete page content. |
| `browser_click(ref)` | Click element by ref (e.g. `@e25`). |
| `browser_type(ref, text)` | Type text into input field. |
| `browser_scroll(direction)` | Scroll up or down. |
| `browser_console(expression)` | Run JS, inspect DOM, set form values. |
| `browser_console(clear=true)` | Clear message buffers. |

## Workflow

### 1. Navigate and handle dialogs

```python
browser_navigate(url)
# Often there's a cookie/consent dialog — click the accept button first
browser_snapshot()
# Look for "agree", "accept", "同意" buttons
browser_click('@eref')
```

### 2. Read the page

- Default `browser_snapshot()` returns only **interactive elements** — this is usually enough.
- Use `full=true` when you need hidden/static content (terms text, footers, hidden tables).

### 3. Find and fill forms

Forms use HTML elements mapped to refs. Common patterns:

**Inputs / textboxes:**
```python
browser_snapshot()  # find textbox ref
browser_type('@eref', 'value')
```

**Comboboxes / selects (click-to-open often fails):**
```python
# If clicking the dropdown or options fails with DOM errors,
# use JavaScript directly:
browser_console('''
  document.getElementById('select_location01').value = 'TaiPei';
  document.getElementById('select_location01').dispatchEvent(new Event('change', {bubbles: true}));
  'done'
''')
```

**Find form element IDs:**
```python
browser_console('''
  Array.from(document.querySelectorAll('select, input')).map(el =>
    ({tag: el.tagName, type: el.type, name: el.name, id: el.id, value: el.value}))
''')
```

### 4. Submit and read results

```python
browser_click('@search_button_ref')
# Wait a beat, then:
browser_snapshot()
# Or scroll if results are below the fold
browser_scroll('down')
browser_snapshot()
```

### 5. Find deeper data (links, sub-pages)

- The accessibility tree shows `link` elements with `@ref` IDs.
- Click to open detail pages, then `browser_snapshot` again.
- Each page load resets the ref IDs — they're session-scoped.

## Common Pitfalls

1. **Cookie/consent dialogs** — always handle them first or the page is blocked.
2. **Combobox dropdown clicks fail** — use `browser_console` with JS instead of clicking `<option>` elements.
3. **Ref IDs change per page load** — never hardcode `@e25`. Always snapshot first, then click the found ref.
4. **Results below the fold** — `browser_scroll('down')` before snapshotting if you expect a table or list.
5. **Server-side rendering** — after clicking "search", the page often reloads. Take a fresh snapshot after navigation.
6. **Session-scoped refs** — `@e5` from one snapshot means nothing in the next.

## Reading the Accessibility Tree

The tree uses this format:
```
- heading "Page Title" [level=2, ref=e8]
- combobox "出發站" [expanded=false, ref=e22]: 台北
  - MenuListPopup
    - option "台北" [selected, ref=e45]
- textbox "出發日期" [ref=e33]: 2026/05/17
- button "查詢" [ref=e25]
- link "06:26 01:43 08:40" [ref=e26]
  - StaticText "06:26"
  - StaticText "08:40"
```

Key attributes to look for:
- `ref` — clickable/fillable element ID
- `text` or `StaticText` — readable content
- `[selected]` — which option is chosen
- `[level=N]` — heading level
- `[expanded=false]` — collapsed UI (dropdown)

## Complete Example: HSR Schedule Search

```python
# 1. Navigate
browser_navigate('https://www.thsrc.com.tw/eng/TimeTable/Search.aspx')

# 2. Handle cookie dialog
browser_snapshot()
browser_click('@cookie_accept_ref')

# 3. Check form is visible
browser_snapshot()  # see combobox refs for departure/arrival

# 4. Set departure via JS (clicks on combobox options unreliable)
browser_console("document.getElementById('select_location01').value = 'TaiPei'; 'done'")

# 5. Submit
browser_snapshot()  # find search button ref
browser_click('@search_ref')

# 6. Read results
browser_snapshot()
if results are below fold:
    browser_scroll('down')
    browser_snapshot()
```

## When to Use browser_console

Use it for:
- Reading option lists from `<select>` elements
- Checking if an element exists or has a specific attribute
- Setting form values when clicks fail
- Counting elements on the page

Pattern:
```python
browser_console('document.querySelectorAll("a").length')
browser_console("document.querySelector('combobox[aria-label=\\\\\\\"出發站\\\\\\\"]')?.textContent")
```

## Chrome Extension Content Scripts for SPAs (Polymer, React, Angular)

When building Chrome extensions that interact with modern single-page apps (SPAs), the content script runs in an **isolated world** — it can query the DOM but synthetic events may not reach the page's framework-level event handlers.

### Pattern: The "Click Sequence" for Polymer/SPA Elements

Modern SPAs (especially YouTube Music using Polymer) use pointer events and multi-step event sequences. A simple `.click()` or even `MouseEvent` often fails. Use this sequence:

```javascript
function realClick(el) {
  const rect = el.getBoundingClientRect();
  const cx = Math.round(rect.left + rect.width / 2);
  const cy = Math.round(rect.top + rect.height / 2);

  el.dispatchEvent(new PointerEvent("pointerdown", {
    bubbles: true, cancelable: true,
    clientX: cx, clientY: cy, buttons: 1,
  }));
  el.dispatchEvent(new PointerEvent("pointerup", {
    bubbles: true, cancelable: true,
    clientX: cx, clientY: cy, buttons: 0,
  }));

  el.dispatchEvent(new MouseEvent("mousedown", {
    bubbles: true, cancelable: true, buttons: 1,
  }));
  el.dispatchEvent(new MouseEvent("mouseup", {
    bubbles: true, cancelable: true, buttons: 0,
  }));

  el.dispatchEvent(new MouseEvent("click", {
    bubbles: true, cancelable: true, buttons: 1,
  }));
}
```

### Pattern: Hover-First for Hover-Triggered Menus

Many SPAs use `:hover` or `mouseenter` to reveal menus. Always hover before clicking:

```javascript
function mouseMoveTo(el) {
  const rect = el.getBoundingClientRect();
  el.dispatchEvent(new MouseEvent("mousemove", {
    bubbles: true, cancelable: true,
    clientX: Math.round(rect.left + rect.width / 2),
    clientY: Math.round(rect.top + rect.height / 2),
  }));
}
mouseMoveTo(menuBtn);
await sleep(300);
realClick(menuBtn);
await sleep(1000);
```

### Pattern: jsaction-Based Selectors (Most Reliable)

Google products (YouTube Music, Gmail, Google Docs) use `jsaction` attributes for framework-level event binding. These are **far more reliable** than text-content or `role`-based selectors.

Priority order for Google products:
1. `[jsaction*='action-name']` — the jsaction attribute value
2. `[aria-label='...']` — ARIA labels are stable
3. Text content search — fragile, framework-dependent

### Pitfalls

1. **`[role='menuitem']` vs `[role='listitem']`** — `[role='menuitem']` is an exact match and won't match `[role='listitem']`, but if you accidentally include `[role='listitem']` in the selector, it will match unrelated list items (carousels, recommendations) giving 100+ false positives.
2. **`let` declared mid-file** — in content scripts, `let` declarations in function scope may cause `ReferenceError` if accessed via closure before the declaration line. Always declare `let` variables at the top of the scope.
3. **`hidePopover()` on non-popover elements** — calling `hidePopover()` on elements that don't have the `popover` attribute throws. Only call it on elements matched by `[popover]`. Use `try/catch` as safety.
4. **Shadow DOM** — Polymer renders inner templates in shadow DOM. Content scripts can't see inside shadow roots with `querySelectorAll`. Use `el.shadowRoot.querySelector()` or look for the element's light-DOM host.
5. **Delay after clicks** — SPAs animate menu open/close. Add `await sleep(800-1200)` after each click to let animations complete.

For detailed debugging patterns from YouTube Music, see `references/polymer-spa-debugging.md`.