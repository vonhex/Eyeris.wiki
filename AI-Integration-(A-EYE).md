# AI Integration (A-Eye)

Eyeris has two modes of A-Eye integration: **passive XMP ingestion** (original behaviour) and **active push analysis** (new in v1.2).

---

## Mode 1 — Passive XMP Ingestion

A-Eye runs independently, scans your NAS, generates descriptions and tags, and writes `.xmp` sidecar files alongside your media. Eyeris picks these up automatically during its regular scan.

**No configuration required** — just make sure A-Eye writes sidecars to the same NAS shares Eyeris is scanning.

---

## Mode 2 — Active Push (requires A-Eye URL in Settings)

Eyeris can push untagged images and videos **directly to your A-Eye instance** for immediate AI analysis, without waiting for A-Eye's own scan cycle.

### Setup

1. Go to **Settings → Integrations**
2. Enter your A-Eye URL (e.g. `http://10.0.1.50:8000`)
3. If your A-Eye instance uses HTTP Basic Auth, enter the username and password
4. Save — the settings survive container recreation

### Sending Untagged Media

Once configured, an **A-Eye card** appears on the Dashboard showing how many untagged images and videos are queued.

- Click **Send to A-Eye** to push all untagged items immediately
- **Images** are sent via path reference — A-Eye reads the file directly from the shared volume
- **Videos** — because A-Eye is an image-analysis tool, Eyeris sends the video's **thumbnail frame** as a JPEG for analysis

### Auto-Import (Background Poll)

Eyeris polls A-Eye's XMP output every **5 minutes** and silently imports any new tags and descriptions written since the last check. There is no need to click "Re-import XMP" manually — tags appear in your catalog automatically after A-Eye finishes.

The manual **Re-import XMP** button on the Dashboard is still available if you want to trigger an immediate re-sync.

---

## Authentication

If your A-Eye instance is password-protected, set **Username** and **Password** in Settings → Integrations. Eyeris sends HTTP Basic Auth credentials on every request.

---

## Benefits

| Feature | Details |
|---|---|
| Semantic search | Find photos by description ("sunset over mountains") |
| Auto-categorisation | AI-defined categories: Portrait, Landscape, Event, etc. |
| Video analysis | Thumbnail frame analysed automatically |
| Zero manual effort | Tags appear within 5 minutes of A-Eye finishing |
