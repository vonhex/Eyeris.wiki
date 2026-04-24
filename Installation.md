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

## Option 1: Unraid (Standard Manual Install)

Since Eyeris is in early release, you will need to add it manually to your Unraid Docker tab.

### 1. Create the Container
1. Go to the **Docker** tab in Unraid.
2. Click **Add Container** at the bottom.
3. **CRITICAL:** Toggle the **Advanced View** switch in the top right corner.
4. Set **Name** to `eyeris`.
5. Set **Repository** to `ghcr.io/vonhex/eyeris:latest`.
6. Set **WebUI** to `http://[IP]:[PORT:8000]`.

### 2. Configure Path Mappings
Click **Add another Path, Port, Variable, Label or Device** for each of these:

*   **Path: Media Storage**
    *   Container Path: `/data/images`
    *   Host Path: `/mnt/user/Pictures/` (or your Unassigned Device path like `/mnt/disks/Photos`)
    *   **Access Mode:** Choose **Read/Write - Slave** if using an Unassigned Device / NAS mount. This ensures the container maintains connection to the mount.
*   **Path: Thumbnails**
    *   Container Path: `/data/thumbnails`
    *   Host Path: `/mnt/user/appdata/eyeris/thumbnails`
*   **Path: Database**
    *   Container Path: `/data/db`
    *   Host Path: `/mnt/user/appdata/eyeris/db`

### 3. Configure Port
*   **Port: Web UI**
    *   Container Port: `8000`
    *   Host Port: `8000`

### 4. GPU Acceleration (Optional)
If you want to use your GPU for face detection, add the following based on your hardware:

#### NVIDIA Users:
*   **Extra Parameters** (near the top): `--gpus all`
*   **Variable**: `NVIDIA_VISIBLE_DEVICES` = `all`
*   **Variable**: `NVIDIA_DRIVER_CAPABILITIES` = `all`
*   *Note: Requires "NVIDIA Container Toolkit" plugin installed on Unraid.*

#### Intel / AMD iGPU Users:
*   **Extra Parameters**: `--device /dev/dri:/dev/dri`
*   *Note: This allows the container to access the render nodes for hardware-accelerated processing.*

### 5. NAS Credentials (Optional)
**Only add these if your photos are NOT already mounted to Unraid.** If you mapped `/data/images` to a local folder in Step 2, you can skip these entirely:
*   `SMB_HOST`, `SMB_USERNAME`, `SMB_PASSWORD`, `SMB_SHARES`

---

## Option 2: Docker CLI (Standard Linux)

The easiest way to run Eyeris on generic Linux or Windows systems.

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
Add the `--gpus all` flag and environment variables to the command above.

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

---

## Post-Installation

On first load, Eyeris auto-generates a login with the default password **`eyeris`**. 

**Important:** Change your password immediately via **Settings → Change Password**. There is no multi-user support — one password controls all access.
