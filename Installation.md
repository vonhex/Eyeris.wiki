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

If you use Unraid, the fastest way to install is using the **Docker Compose Manager** plugin.

1.  Install the **Docker Compose Manager** plugin from Community Apps if you don't have it.
2.  Go to the **Docker** tab and click **Add New Stack**.
3.  Name it `eyeris` and paste the following:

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
      - /mnt/user/Pictures:/data/images:ro  # Change to your photo path
    environment:
      - SMB_HOST=192.168.1.x
      - SMB_USERNAME=youruser
      - SMB_PASSWORD=yourpass
      - SMB_SHARES=photos,media
      - PUID=99       # Unraid nobody user
      - PGID=100      # Unraid users group
    restart: unless-stopped
```
4.  Click **Save** and then **Compose Up**.

---

## Option 2: Docker CLI

The easiest way to run Eyeris on generic Linux or Windows systems. No manual dependency management required.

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

## Option 3: Install Script (Linux)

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
