---
name: nvidia-driver-workaround
description: Workaround for Ubuntu NVIDIA DKMS packaging issue where version 575 depends on 580 as DKMS base
author: Hermes Agent
---

# NVIDIA 575 on Ubuntu 24.04 — DKMS Dependency Workaround

## Background

Ubuntu's NVIDIA DKMS packaging reuses version 580 as the **mandatory DKMS base source** for all other driver versions. `nvidia-dkms-575-open` depends on `nvidia-dkms-580-open`. You cannot install 575 DKMS modules via apt alone — the 580 DKMS tree must exist.

The NVIDIA `.run` installer is completely independent of apt and bypasses this constraint entirely.

## Steps

### 1. Run the NVIDIA .run installer

The `.run` installer will install its own compiled driver (typically 580 family) directly, completely ignoring apt dependencies:

```bash
sudo bash /tmp/NVIDIA-Linux-x86_64-575.64.03.run \
  --dkms \
  --no-distro-scripts \
  --no-questions \
  --no-x-check \
  --no-nouveau-check \
  --allow-installation-with-running-driver
```

Key flags:
- `--dkms` — register with DKMS for future kernel updates
- `--no-distro-scripts` — skip Ubuntu apt-aware helper scripts
- `--no-questions` + `--no-x-check` + `--no-nouveau-check` — fully unattended
- `--allow-installation-with-running-driver` — skip the "driver already loaded" check
- `--no-graphics-models` does NOT exist — omit it

⚠️ The .run installer takes a long time (8+ min) on Blackwell/GB200 GPUs due to large driver codebase compilation.

### 2. Purge all apt 580 packages

After the .run installer completes, remove the apt-installed 580 packages:

```bash
# Find and purge all 580 packages
dpkg --list | grep -- '-580' | grep nvidia | awk '{print $2}' | while read pkg; do
    sudo dpkg --purge --force-depends "$pkg"
done
sudo apt-get autoremove -y
```

Also unload any loaded nvidia/nouveau modules first:
```bash
sudo modprobe -r nvidia_uvm nvidia_drm nvidia_modeset nvidia 2>/dev/null || true
sudo modprobe -r nouveau 2>/dev/null || true
```

### 3. Force reinstall all 575 .deb packages from apt cache

All 575 packages should already be cached in `/var/cache/apt/archives/`. Force install them ignoring all dependency conflicts:

```bash
CACHE="/var/cache/apt/archives"
for deb in "$CACHE"/libnvidia-cfg1-575*.deb \
           "$CACHE"/libnvidia-compute-575*.deb \
           "$CACHE"/libnvidia-decode-575*.deb \
           "$CACHE"/libnvidia-encode-575*.deb \
           "$CACHE"/libnvidia-extra-575*.deb \
           "$CACHE"/libnvidia-fbc1-575*.deb \
           "$CACHE"/libnvidia-gl-575*.deb \
           "$CACHE"/nvidia-compute-utils-575*.deb \
           "$CACHE"/nvidia-dkms-575-open*.deb \
           "$CACHE"/nvidia-driver-575-open*.deb \
           "$CACHE"/nvidia-kernel-common-575*.deb \
           "$CACHE"/nvidia-kernel-source-575-open*.deb \
           "$CACHE"/nvidia-utils-575*.deb \
           "$CACHE"/xserver-xorg-video-nvidia-575*.deb; do
    [ -f "$deb" ] || continue
    sudo dpkg --install --force-depends "$deb"
done
```

### 4. Verify

```bash
modinfo nvidia | grep version
nvidia-smi --query-gpu=name,driver_version,memory.total --format=csv
dpkg --list | grep -- '-575' | grep nvidia
```

## Troubleshooting

- **"No devices were found"** after install: modules may not be loaded. Run `sudo modprobe nvidia nvidia_uvm nvidia_modeset nvidia_drm`.
- **Installer hanging 10+ min**: Normal for Blackwell/GB200 class GPUs. The kernel module compilation is large.
- **.run file deleted**: Re-download from `https://us.download.nvidia.com/XFree86/Linux-x86_64/575.64.03/NVIDIA-Linux-x86_64-575.64.03.run`
- **SSH timed out**: The `.run` installer with DKMS + initramfs rebuild can take 10-20 min. Background job may timeout. Use longer expect timeouts.

## Reference Files

- NVIDIA installer: `/tmp/NVIDIA-Linux-x86_64-575.64.03.run` (on remote)
- Purge script: `/home/u/Desktop/purge_580.sh` (on remote)
- Force reinstall script: `/home/u/Desktop/force_reinstall_575.sh` (on remote)
- Helper scripts: `/tmp/install_run_final.sh`, `/tmp/fix_install.sh`, `/tmp/apt_install.sh`
