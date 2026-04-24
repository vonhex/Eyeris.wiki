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

## Option 1: Unraid (Easiest Method)

Most Unraid users already have their NAS shares or external drives mounted via the **Unassigned Devices** plugin or standard User Shares. In this case, you do **not** need to provide SMB credentials to Eyeris.

### 1. Setup with Docker Compose Manager
If you have the **Docker Compose Manager** plugin:
1. Go to the **Docker** tab and click **Add New Stack**.
2. Name it `eyeris` and use the following template:

```yaml
services:
  eyeris:
    image: ghcr.io/vonhex/eyeris:latest
    container_name: eyeris
    ports:
      - "8000:8000"
    volumes:
      - /mnt/user/appdata/eyeris/thumbnails:/data/thumbnails
      - /mnt/user/appdata/eyeris/db:/data/db
      - /mnt/disks/YOUR_SHARE:/data/images:ro  # Map your Unassigned Device or Share here
    environment:
      - PUID=99       # Unraid nobody user
      - PGID=100      # Unraid users group
    restart: unless-stopped
```
3. Click **Save** and then **Compose Up**.

### 2. Manual GUI Method
If adding via the standard Unraid Docker GUI:
1. Set **Repository** to `ghcr.io/vonhex/eyeris:latest`.
2. **Path Mapping**: Map `/data/images` to your local mount point (e.g., `/mnt/disks/Photos` or `/mnt/user/Pictures`).
3. **Skip SMB Variables**: You can leave `SMB_HOST`, `SMB_USERNAME`, etc., empty if your files are already mounted to the Unraid OS.

---

## Option 2: Docker CLI (Standard Linux)

The easiest way to run Eyeris on generic Linux or Windows systems using SMB credentials.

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

## Option 3: Install Script (Native Linux)

A streamlined script for native Linux installations (Ubuntu, Debian, Fedora).

```bash
# Download latest release
curl -fsSL https://github.com/vonhex/Eyeris/releases/latest/download/eyeris-latest.tar.gz | tar -xz
cd eyeris-*

# Install (creates venv, installs deps, sets up .env)
./install.sh

# Edit your NAS settings
nano .env

# Start
./start.sh
```

**Optional: install as a systemd service** (runs on boot, auto-restarts):

```bash
sudo ./install.sh --service
# Manage with: systemctl {start|stop|restart|status} eyeris
# Logs:        journalctl -u eyeris -f
```

---

## Post-Installation

On first load, Eyeris auto-generates a login with the default password **`eyeris`**. 

**Important:** Change your password immediately via **Settings → Change Password**. There is no multi-user support — one password controls all access.
