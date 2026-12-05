<div align="center">

# 🎄 Party Gallery

### Event Photo Sharing & Automated Photo Booth

**Built for the Hofers Christmas 2026**

*Guests share photos from their phones. The gallery fills up live. The photo booth does the rest.*

</div>

---

## Overview

Party Gallery is a self-hosted photo sharing and photo booth system for a single event. It runs on a home server in Docker and needs no accounts, no apps to install, and no cloud photo service.

Guests scan a QR code with their phone, upload the photos they take during the party, or step up to the photo booth and take framed booth strips. Every photo appears in the live gallery within seconds — on the big display, and on any phone connected to the event.

Everything stays on your own server. When the party is over, the photos are already home.

## Features

- **📸 Guest uploads** — Guests scan a QR code and share photos straight from their phone browser. No app, no sign-up.
- **🎞️ Automated photo booth** — Timed booth sessions with a themed frame and print-style layouts: **1, 2, 4, or 6 photos** per strip.
- **🎨 Filters** — Color or black & white booth photos, selectable per session.
- **🖥️ Live gallery** — A slideshow display that updates in real time as new photos arrive, built for a tablet or TV in kiosk mode.
- **🌐 Works beyond the room** — A Cloudflare tunnel gives guests a public link, so the booth camera and uploads work from any phone, on any network.
- **🖨️ Printable QR sheet** — A ready-to-print page with the upload and booth QR codes to place around the venue.
- **🛡️ Sensible limits built in** — Per-file and per-batch upload limits, rate limiting, and automatic retention so a busy night can't fill the disk or knock the server over.
- **🔒 Private by design** — Photos live in one folder on your server. Nothing is posted, synced, or shared anywhere else.

## How It Works

```
  Guest phones ──scan QR──► Upload page ──┐
                                          ├──► Party Gallery server ──► Live gallery display
  Photo booth ────camera──► Booth page ───┘         (Docker)              (tablet / TV)
```

1. The server starts both the gallery app and a Cloudflare tunnel.
2. The launch script detects the public tunnel address and generates fresh QR codes for it.
3. Guests scan a code to open the upload page or the photo booth.
4. Uploaded and booth photos are saved on the server and pushed to the live gallery instantly via WebSockets.

## Pages

| Page | Address | Purpose |
|---|---|---|
| **Live Gallery** | `/gallery.html` | Real-time slideshow for the display tablet or TV |
| **Share Your Photos** | `/upload.html` | Guest photo uploads from any phone |
| **Photo Booth** | `/booth.html` | Camera booth with layouts and filters |
| **Print QR Codes** | `/print-qrs.html` | Printable sheet with both QR codes |

## Quick Start

**Requirements:** A Linux server with Docker and Docker Compose V2 installed.

```bash
# 1. Copy the project to the server
#    (target location: /opt/party-gallery)

# 2. Launch everything
cd /opt/party-gallery
chmod +x launch-gallery.sh restore-camwall.sh
./launch-gallery.sh
```

The launch script builds and starts the containers, waits for the app to report healthy, creates the booth frame, finds the public tunnel URL, regenerates both QR codes, and — if a display tablet is attached over ADB — opens the live gallery on it in Fully Kiosk.

When it finishes, it prints the four addresses you need:

```
================ Party Gallery is live ================
Local Gallery URL:        http://<server-ip>:3000/gallery.html
Printable QR Sheet URL:   http://<server-ip>:3000/print-qrs.html
Public Upload URL:        https://<tunnel>.trycloudflare.com/upload.html
Public Photo Booth URL:   https://<tunnel>.trycloudflare.com/booth.html
=======================================================
```

> **Note:** The public tunnel address changes if the tunnel restarts. Re-run `./launch-gallery.sh` to refresh the address and regenerate the QR codes.

### After the event

If the display tablet normally runs a camera wall, return it with:

```bash
./restore-camwall.sh
```

### Run without Docker (development)

```bash
npm install
npm start
# Server listens on port 3000 (override with the PORT environment variable)
```

## Configuration

Event settings live in `config.json` — edit the file and restart the app to apply changes.

| Setting | Default | Description |
|---|---|---|
| `eventTitle` | `the Hofers Christmas 2026` | Name shown across all pages |
| `layouts` | `1, 2, 4, 6` enabled | Booth strip layouts offered to guests |
| `filters` | color + black & white | Booth filters offered to guests |
| `maxFilesPerRequest` | `10` | Maximum photos per upload batch |
| `maxUploadMb` | `25` | Maximum size per photo (oversize files are skipped, the rest of the batch still saves) |
| `maxBatchMb` | `80` | Maximum total size of one upload batch |
| `maxCaptionLen` | `40` | Maximum length of a photo caption |
| `rateLimitPerMin` | `30` | Upload requests allowed per minute, per guest |
| `retentionMaxFiles` | `800` | Oldest photos are removed once the gallery passes this count |
| `slideIntervalMs` | `5000` | Live gallery slideshow interval |
| `maxLiveSlides` | `40` | Maximum photos cycled in the live slideshow |
| `idleResumeMs` | `30000` | Time before an idle gallery resumes its slideshow |
| `attractIdleMs` | `90000` | Idle time before the display attract screen appears |

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Health check — returns `{ "ok": true, "uptime": … }` |
| `GET` | `/api/config` | Current event configuration and public URL |
| `GET` | `/api/photos` | All gallery photos, newest first |
| `POST` | `/api/upload-general` | Guest photo upload (multipart, up to 10 files) |
| `POST` | `/api/upload-booth` | Booth session upload — applies layout, filter, and frame |

New photos are broadcast to connected galleries in real time over Socket.IO (`new-photo` event).

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 20 |
| Server | Express 4 |
| Real-time updates | Socket.IO 4 |
| Image processing | Sharp |
| Uploads | Multer 2 |
| QR generation | qrcode |
| Public access | Cloudflare Tunnel (`cloudflared`) |
| Deployment | Docker + Docker Compose |

All dependencies are pinned to exact versions for a reproducible build.

## Project Structure

```
party-gallery/
├── server.js            # Express + Socket.IO server and API
├── config.json          # Event configuration
├── public/
│   ├── gallery.html     # Live slideshow display
│   ├── upload.html      # Guest uploads
│   ├── booth.html       # Photo booth
│   └── print-qrs.html   # Printable QR sheet
├── assets/              # Booth frame artwork
├── uploads/             # Saved event photos
├── qr/                  # Generated QR codes and active tunnel URL
├── generate-frame.js    # Generates the themed booth frame
├── make-qr.js           # Generates QR codes for a given URL
├── launch-gallery.sh    # One-command startup (Docker, tunnel, QRs, tablet)
├── restore-camwall.sh   # Returns the display tablet to the camera wall
├── Dockerfile
└── docker-compose.yml   # gallery-app + cloudflared services
```

## Limits & Behavior Notes

- Individual photos over 25 MB are skipped without failing the rest of the batch, and a single batch is capped by the `maxBatchMb` setting in `config.json`.
- Too many files in one batch returns `400`; an oversize request returns `413`.
- If the public tunnel doesn't come up within 60 seconds, the launcher falls back to the local network address and reports the booth as degraded — phone cameras require the secure public address, so re-run the launcher once the tunnel is up.
- Photos are stored as files in `uploads/` — back up that one folder and you have the whole event.

---

<div align="center">

**Party Gallery** — made for the Hofers Christmas 2026 🎄

*Scan. Snap. Share. Watch it appear.*

</div>
