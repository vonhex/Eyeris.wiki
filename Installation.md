# Installation Guide

Eyeris offers multiple deployment options to suit your environment.

## Hardware Requirements
... (keeping hardware section)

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
    # Optional: For NVIDIA GPU support
    # deploy:
    #   resources:
    #     reservations:
    #       devices:
    #         - driver: nvidia
    #           count: all
    #           capabilities: [gpu]
```
4.  Click **Save** and then **Compose Up**.

---

## Option 2: Docker CLI
... (rest of the guide)
