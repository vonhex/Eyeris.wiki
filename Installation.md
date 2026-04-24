# Installation Guide

Eyeris offers multiple deployment options to suit your environment.

## Option 1: Docker (Recommended)
The easiest way to run Eyeris. No manual dependency management required.

```bash
docker run -d \
  --name eyeris \
  -p 8000:8000 \
  -v /path/to/thumbnails:/data/thumbnails \
  -v /path/to/db:/data/db \
  -e SMB_HOST=192.168.1.x \
  -e SMB_USERNAME=youruser \
  -e SMB_PASSWORD=yourpass \
  -e SMB_SHARES=photos,media \
  ghcr.io/vonhex/eyeris:latest
```

## Option 2: Install Script (Linux)
A streamlined script for native Linux installations.

```bash
curl -fsSL https://github.com/vonhex/Eyeris/releases/latest/download/eyeris-latest.tar.gz | tar -xz
cd eyeris-*
./install.sh
# Edit .env with your NAS details
./start.sh
```

## Option 3: Manual Source Install
For developers or specific custom requirements.

### Backend
1. Create venv: `python3 -m venv venv && source venv/bin/activate`
2. Install deps: `pip install -r backend/requirements.txt`
3. Configure: `cp .env.example .env` and edit.

### Frontend
1. Install node modules: `cd frontend && npm install`
2. Build: `npm run build`

## Post-Installation
On first run, Eyeris creates a default user with password `eyeris`. **Change this immediately** in Settings.
