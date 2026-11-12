# Quick Start

## Requirements

| Tool | Used for |
| :--- | :--- |
| [mise](https://mise.jdx.dev) | Go 1.27, Node 24, pnpm 10 as defined in `mise.toml`, tasks |
| Podman | Builder image for the Pi (cross compile with cgo against `libsane`) |
| Raspberry Pi 4 with Raspberry Pi OS (Bookworm, arm64) | Target system, `libsane` installed |

> **Note:** The builder image is based on Debian Bookworm so that the glibc of the binary matches Raspberry Pi OS Bookworm.

## Build

```bash
mise run builder   # once: create the builder image sarah-builder
mise run build     # build the web UI, then create sarah-pi4 in the container
```

| Task | Does |
| :--- | :--- |
| `mise run builder` | `podman build -t sarah-builder .` |
| `mise run ui` | `pnpm install --frozen-lockfile` and `pnpm build` in `web/`, output in `src/ui/dist/` |
| `mise run build` | `ui`, then `build-pi.sh` in the container: `go mod vendor` and `go build -mod=vendor` → `sarah-pi4` |

If the binary is built without building the web UI first, it still runs; `/ui/` is then unavailable and sarah logs "Web UI not available".

## Deploy to the Pi

The service runs as the systemd unit `sarah.service` from `/home/pi/sarah/` (see [[Installation-and-Operation]]).

```bash
scp sarah-pi4 pi@raspberrypi.local:/home/pi/sarah/sarah-pi4.new
```

```bash
cd /home/pi/sarah
cp sarah-pi4 sarah-pi4.old
chmod +x sarah-pi4.new && mv sarah-pi4.new sarah-pi4
sudo systemctl restart sarah
journalctl -u sarah -n 30 --no-pager
```

> **Note:** Copy under a new name first, then rename. A running executable cannot be overwritten directly ("Text file busy").

## First scan

1. Open `http://raspberrypi.local:7575/ui/`.
2. Under **Scan** choose the paper size (e.g. A4), mode and resolution, then click **Scan**.
3. Under **Watchers** → **New watcher** press a button on the scanner; it is selected automatically. Set options and the file name template, then save.
4. To get scans into paperless, set up a PDF post-process: [[Paperless-Integration]]. Own scripts: [[Post-Processes]].

## Developing the web UI

```bash
cd web
SARAH_API=http://raspberrypi.local:7575 pnpm dev
```

The Vite dev server proxies the API paths (`/version`, `/list`, `/config`, `/scan`, `/watch`, `/preview`, `/events`, `/i18n`, `/post-process`) to the given sarah instance. Without `SARAH_API` the target is `http://localhost:7575`.

> **Note:** `typescript` is pinned to 6.x because `vue-tsc` does not work with TypeScript 7 (the native Go version) yet.
