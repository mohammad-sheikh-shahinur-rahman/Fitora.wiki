# Self-Hosting

Fitora works fully offline on the phone. A self-hosted server is **optional** and adds browser access, media storage, and multi-device sync.

## Quick Start with Docker

```bash
git clone https://github.com/mohammad-sheikh-shahinur-rahman/Fitora.git
cd Fitora
docker compose up -d
```

By default the web UI is served on port `8080`. Data lives in `./gymmane-data`.

### Environment Variables

| Variable | Purpose |
| --- | --- |
| `GYMMANE_PORT` | Host port (default `8080`) |
| `GYMMANE_PASSWORD` | Single-user password protection |
| `GYMMANE_PEOPLE` | Multi-user support |
| `GYMMANE_SYNC` | Enable phone synchronization |
| `GYMMANE_KEEP_DAYS` | Days of previous-state backups to keep |

The `GYMMANE_*` names are kept for compatibility with existing deployments and backups.

## Installers

The repository ships installers and templates under `selfhost/`:

- Linux/macOS: `selfhost/install.sh`
- Windows: `selfhost/install.ps1`
- Proxmox: `selfhost/proxmox.sh`
- Unraid template: `selfhost/unraid/gymmane.xml`

See [SELFHOST.md](https://github.com/mohammad-sheikh-shahinur-rahman/Fitora/blob/main/SELFHOST.md) for step-by-step instructions, reverse proxy notes, Syncthing sync, and updates.

## Features

- Browser UI for workouts, nutrition, progress and settings.
- Revision-based conflict checks and daily backups of previous state.
- Password sessions and rate limiting covered by server tests.
- Optional Syncthing profile for phone data sync.
- Self-hosted CI workflow for building multi-arch server and web images.

## Security Notes

- Put the server behind HTTPS (a reverse proxy such as Caddy or Nginx) if exposed to the internet.
- Set `GYMMANE_PASSWORD` or `GYMMANE_PEOPLE` before exposing the server publicly.
- Keep regular backups of the data directory.
