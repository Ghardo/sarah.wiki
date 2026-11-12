# Quick Start

## Requirements

| Tool | Used for |
| :--- | :--- |
| [mise](https://mise.jdx.dev) | Go 1.27, Node 24, pnpm 10 as defined in `mise.toml`, tasks |
| Docker (default) or Podman | One builder image per target (cross compile with cgo against `libsane`). Podman: `CONTAINER=podman` |
| Target system with glibc 2.36 or newer and `libsane` | e.g. Raspberry Pi OS / Debian 12 Bookworm, Ubuntu 23.04 or newer |

> **Note:** The builder images are based on Debian Bookworm so that the glibc of the binary matches Raspberry Pi OS Bookworm. Older systems (glibc older than 2.36) cannot run the binary.

## Targets

| Target | Binary | Runs on |
| :--- | :--- | :--- |
| `arm64` | `dist/sarah-linux-arm64` | Raspberry Pi 3, 4, 5, Zero 2 W with 64-bit OS, any other arm64 Linux |
| `armv7` | `dist/sarah-linux-armv7` | Raspberry Pi 2, 3, 4, 5 with 32-bit OS (armhf) |
| `amd64` | `dist/sarah-linux-amd64` | 64-bit x86 Linux |

Pi 3, 4 and 5 with a 64-bit OS use the same binary. Pi 1 and Zero (ARMv6) are not supported. `uname -m` on the target tells the architecture: `aarch64` → `arm64`, `armv7l` → `armv7`, `x86_64` → `amd64`.

## Build

```bash
mise run build:arm64   # one target: web UI, vendor, builder image, binary
mise run build         # all targets
```

| Task | Does |
| :--- | :--- |
| `mise run ui` | `pnpm install --frozen-lockfile` and `pnpm build` in `web/`, output in `src/ui/dist/` |
| `mise run vendor` | `go mod vendor` on the host (the container builds with `-mod=vendor`) |
| `mise run builder:<target>` | `docker build --build-arg TARGET=<target> -t sarah-builder-<target> .` (cached after the first run) |
| `mise run build:<target>` | `ui`, `vendor`, `builder:<target>`, then `build.sh` in the container: `go build -mod=vendor` → `dist/sarah-linux-<target>` |
| `mise run build` | `build:arm64`, `build:armv7` and `build:amd64` (in parallel) |

The container tool comes from the environment variable `CONTAINER` (default `docker`). For Podman: `CONTAINER=podman mise run build`, or permanently in a `mise.local.toml`:

```toml
[env]
CONTAINER = "podman"
```

If the binary is built without building the web UI first, it still runs; `/ui/` is then unavailable and sarah logs "Web UI not available".

## Deploy to the Pi

The service runs as the systemd unit `sarah.service` from `/home/pi/sarah/` (see [[Installation-and-Operation]]).

```bash
scp dist/sarah-linux-arm64 pi@raspberrypi.local:/home/pi/sarah/sarah.new
```

```bash
cd /home/pi/sarah
cp sarah sarah.old
chmod +x sarah.new && mv sarah.new sarah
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
