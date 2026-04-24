# Installation Guide

Eyeris offers multiple deployment options to suit your environment.

## Hardware Requirements

### Minimum (CPU Only)
*   **RAM:** 4GB
*   **CPU:** Any modern x86_64 processor
*   **Storage:** 2GB for the application and models (plus space for your thumbnails)

### Recommended (GPU Accelerated)
For faster face detection and grouping during large library scans:
*   **GPU:** NVIDIA GPU with **2GB+ VRAM**
*   **Software:** NVIDIA Driver 525+ and [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)

---

## Option 1: Docker (Recommended)
The easiest way to run Eyeris. No manual dependency management required.

### CPU Version
```bash
docker run -d \
  --name eyeris \
  -p 8000:8000 \
  -v ./thumbnails:/data/thumbnails \
  -v ./db:/data/db \
  -e SMB_HOST=192.168.1.x \
  -e SMB_USERNAME=youruser \
  -e SMB_PASSWORD=yourpass \
  -e SMB_SHARES=photos,media \
  ghcr.io/vonhex/eyeris:latest
```

### GPU Version (NVIDIA)
Add the `--gpus all` flag to the command above. Eyeris will automatically detect CUDA and switch to GPU processing for face detection.

---

## Option 2: Unraid
If you are using Unraid, the Docker image may appear as an "orphaned" or "stopped" image if you pull it via CLI. This is because Unraid requires a template to manage the container.

### How to Install on Unraid:
1.  Go to the **Docker** tab in Unraid.
2.  Click **Add Container** at the bottom.
3.  Set **Name** to `eyeris`.
4.  Set **Repository** to `ghcr.io/vonhex/eyeris:latest`.
5.  Add the following **Path** mappings:
    *   `/data/thumbnails` -> `/mnt/user/appdata/eyeris/thumbnails`
    *   `/data/db` -> `/mnt/user/appdata/eyeris/db`
6.  Add the following **Variables**:
    *   `SMB_HOST`, `SMB_USERNAME`, `SMB_PASSWORD`, `SMB_SHARES`.
7.  (Optional) For NVIDIA GPU support:
    *   Switch to **Advanced View** (top right).
    *   Add `--gpus all` to the **Extra Parameters** field.
    *   Add a Variable: `NVIDIA_VISIBLE_DEVICES` = `all`.
    *   Add a Variable: `NVIDIA_DRIVER_CAPABILITIES` = `all`.

---

## Option 3: Install Script (Linux)
A streamlined script for native Linux installations.

```bash
curl -fsSL https://github.com/vonhex/Eyeris/releases/latest/download/eyeris-latest.tar.gz | tar -xz
cd eyeris-*
./install.sh
# Edit .env with your NAS details
./start.sh
```
