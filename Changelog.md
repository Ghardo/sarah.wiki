# Changelog

Reconstructed from the development history. The changes from 2026 on were developed in a separate repository and merged here in one go.

| Date | Change |
| :--- | :--- |
| 2026-11-07 | Version 2.6.0: preview scan `POST /preview` (whole bed, about 75 dpi, no file, no post-scan script) and area selection as a rectangle with corner handles in the web UI |
| 2026-11-06 | Beeper removed (feedback now comes through the web UI) |
| 2026-11-06 | Web UI (Vue 3) at `/ui/`, Server-Sent Events `/events`, preview `/preview/last`, languages at runtime (`/i18n`, `SARAH_LOCALES_DIR`), mise tasks, `build-pi.sh` |
| 2026-11-06 | Fixed locking between watcher and scans: fixed lock order, no more use of closed connections, `/config` without "device busy" |
| 2026-11-06 | Go 1.27, `github.com/Ghardo/sane` instead of `tjgq/sane`, gin 1.12 and cors 1.7 (vulnerabilities GO-2021-0052, GO-2023-1737, GO-2024-2955), `go fix` |
| 2026-11-06 | Beeper on GPIO 18, devices discovered only once at startup, sensor options cached |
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
    d --> e["Beeper removed"]
    e --> f["2.6.0: preview scan,<br>area selection"]
```
[Large diagram](diagrams/changelog-timeline.svg)
