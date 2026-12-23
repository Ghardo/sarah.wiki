# Changelog

Reconstructed from the development history. The changes from 2026 on were developed in a separate repository and merged here in one go.

| Date | Change |
| :--- | :--- |
| 2026-12-23 | Version 2.11.1: the web UI remembers the scanner with vendor and model, shows it right away and loads its options at once; the device list is refreshed in the background, a notice appears when the scanner is gone. Scanning only with a known scanner, see [[Web-UI#scanner-selection]] |
| 2026-11-13 | "Tested with" table in the README (LiDE 220, PIXMA MG2500) |
| 2026-11-13 | Diagnostics script `scripts/sarah-diagnostics.sh` (system, SANE, USB permissions, devices and options, watchers, button test via `/events`, optional preview scan, log with repeated messages collapsed), issue form "Scanner report", wiki page [[Reporting-Scanner-Problems]] |
| 2026-11-13 | Support for the `pixma` backend (tested with a Canon PIXMA MG2500): buttons from the group `Buttons` (`button-1`, `button-2`), `button-update` before reading, reopen after a press. Device registry (`src/devices.go`): device names that change (pixma without serial while open, new USB address) are mapped to the present device, watchers store `DeviceVendor`/`DeviceModel`. Watchers of missing scanners are paused instead of polled every 50 ms (log flood), shown as "scanner missing" in the web UI, `device_present` in `/watch/list`, new discovery every `SARAH_DISCOVERY_INTERVAL`. `/list` under `saneDeviceMutex` |
| 2026-11-12 | Build for several architectures: `arm64` (Pi 3/4/5 64-bit), `armv7` (32-bit Raspberry Pi OS), `amd64`. One builder image per target, mise tasks `build:<target>` and `build`, binaries in `dist/sarah-linux-<target>`, `build.sh` replaces `build-pi.sh`, Docker by default, Podman via `CONTAINER=podman`. The binary on the target is now named `sarah` instead of `sarah-pi4` |
| 2026-11-12 | Version 2.9.0: multiple post-processes: `SARAH_POST_PROCESS_DIR` with `manifest.json`, field `PostProcess` for scan and watcher (default, `none`, ID), "Post-process" tab with download/upload and an explanation of the environment, REST `/post-process`, events `post-processes-changed` and `post-process-finished`, sequential execution, new variables (`SARAH_SCAN_PATH`, `SARAH_SCAN_DOC`, `SARAH_SCAN_INDEX` …), hint on `PATH` and mise shebangs. `SARAH_POST_SCAN_PROCESS` is gone |
| 2026-11-07 | Version 2.8.0: fixed timings and defaults configurable via environment variables (`SARAH_POLL_INTERVAL`, cooldowns, error limit, start delay, preview resolution, JPEG quality, file name template, date/time format, file permissions, SSE ping), `GET /defaults` for the web UI |
| 2026-11-07 | Version 2.7.0: scans as PNG or JPEG (quality 1–100) per scan and watcher, in API and web UI. Resolution in the metadata (PNG `pHYs`, JPEG JFIF) |
| 2026-11-07 | Web UI: technical option names only in the tooltip, LF line endings everywhere |
| 2026-11-07 | Version 2.6.0: preview scan `POST /preview` (whole bed, about 75 dpi, no file, no post-scan script) and area selection as a rectangle with corner handles in the web UI |
| 2026-11-06 | Web UI (Vue 3) at `/ui/`, Server-Sent Events `/events`, preview `/preview/last`, languages at runtime (`/i18n`, `SARAH_LOCALES_DIR`), mise tasks, `build-pi.sh` |
| 2026-11-06 | Fixed locking between watcher and scans: fixed lock order, no more use of closed connections, `/config` without "device busy" |
| 2026-11-06 | Go 1.27, `github.com/Ghardo/sane` instead of `tjgq/sane`, gin 1.12 and cors 1.7 (vulnerabilities GO-2021-0052, GO-2023-1737, GO-2024-2955), `go fix` |
| 2026-11-06 | Devices discovered only once at startup, sensor options cached |
| 2026-03-06 | Bug fixes |
| 2026-03-06 | Sensors (group `Sensors`) instead of a name heuristic for buttons |
| 2026-03-06 | Builder image (Docker/Podman) for the Pi 4 |
| 2026-03-06 | Document counter `{doc}` and `NewDoc` |
| 2026-03-06 | Changes for paperless, new layout (`src/`, `systemd/`) |
| 2020-08-28 | Go modules |
| 2020-04 | Original REST API for SANE (scan, device list, configuration, JSON responses) |

```mermaid
%% diagram: changelog-timeline
flowchart TD
    z["2020: REST API for SANE"] --> a
    a["2026-03: watchers,<br>paperless integration, Pi builder"] --> b["2026-11: Go 1.27,<br>sane fork, new dependencies"]
    b --> c["Locking fixed"]
    c --> d["Web UI, SSE, languages"]
    d --> f["2.6.0: preview scan,<br>area selection"]
    f --> g["2.7.0: PNG/JPEG,<br>dpi in the metadata"]
    g --> h["2.8.0: fine tuning<br>via environment variables"]
    h --> i["2.9.0: multiple post-processes<br>with manifest and web UI"]
    i --> j["Build for arm64,<br>armv7 and amd64"]
    j --> k["2.10.0: pixma, device registry,<br>diagnostics script"]
    k --> l["2.11.1: remembered scanner at once,<br>checked in the background"]
```
[Large diagram](diagrams/changelog-timeline.svg)
