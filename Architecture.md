# Architecture

sarah is a single Go program (package `main` in `src/`) with gin as the HTTP server and `github.com/Ghardo/sane` (cgo binding to `libsane`). The web UI is generated at build time and embedded.

## Modules

```mermaid
%% diagram: architecture-modules
flowchart LR
    subgraph web["web/ (Vue 3, Vite)"]
        app["App.vue<br>views, components"]
        apits["api.ts"]
        evts["events.ts<br>EventSource"]
        i18nts["i18n.ts"]
    end
    subgraph src["src/ (Go, package main)"]
        sarah["sarah.go<br>main, REST, watcher loop, doScan"]
        events["events.go<br>eventBroker, scanInfo"]
        ui["ui.go<br>/ui/, /preview/last"]
        preview["preview.go<br>POST /preview"]
        i18n["i18n.go<br>/i18n"]
        locales[("locales/*.json")]
        dist[("ui/dist")]
    end
    sane["github.com/Ghardo/sane<br>cgo → libsane"]
    scanner(["USB scanner"])

    app --> apits
    app --> evts
    app --> i18nts
    apits -->|"REST"| sarah
    evts -->|"GET /events"| events
    i18nts -->|"GET /i18n"| i18n
    web -.->|"pnpm build"| dist
    dist -.->|"go:embed"| ui
    locales -.->|"go:embed"| i18n
    sarah --> events
    sarah --> ui
    sarah --> preview
    preview -->|"scanDevice()"| sarah
    sarah --> sane --> scanner
```
[Large diagram](diagrams/architecture-modules.svg)

The path from the scan via `SARAH_SCAN_DIR` and the post-scan script to paperless is shown in [[Paperless-Integration#data-flow]].

| File | Responsibility |
| :--- | :--- |
| `src/sarah.go` | `main`, `loadConfig`, routes, REST handlers, `globalWatcherLoop`, `doScan` / `scanDevice`, `generateFilename`, `watchers.json` |
| `src/preview.go` | `POST /preview`: `previewOptions` (whole bed, about 75 dpi, `preview=true`), `closestAllowed` |
| `src/events.go` | `eventBroker` (SSE), `beginScan` / `done` / `fail`, running scans |
| `src/ui.go` | Embedding `//go:embed all:ui`, serving `/ui/*` with SPA fallback, `storeLastScan` / `/preview/last` |
| `src/i18n.go` | Embedding `//go:embed locales/*.json`, `/i18n` and `/i18n/:code` with `SARAH_LOCALES_DIR` |

## Startup

```mermaid
%% diagram: startup-sequence
sequenceDiagram
    participant M as main()
    participant S as libsane
    participant W as globalWatcherLoop
    participant H as gin

    M->>M: loadConfig(), create SARAH_SCAN_DIR
    M->>S: sane.Init()
    M->>M: initializePersistentWatchers() (wait 5 s, load watchers.json)
    M->>W: go globalWatcherLoop()
    W->>S: sane.Devices() once
    M->>H: routes, registerUI() and registerLocales() if enabled
    M->>H: Run() or RunTLS()
```
[Large diagram](diagrams/startup-sequence.svg)

## Locking

The watcher loop keeps one connection open per device (`watcherConns`). Scans via the API need exclusive access to the device. Two mutexes handle this:

| Mutex | Protects |
| :--- | :--- |
| `saneDeviceMutex` | every access to libsane connections (open, read, scan, close) |
| `watcherConnMutex` | the `watcherConns` map |

Rules:

- **Fixed order:** always `saneDeviceMutex` first, then `watcherConnMutex`. The helpers `currentWatcherConn()` and `takeWatcherConn()` assume that `saneDeviceMutex` is held.
- **Never use closed connections:** whoever closes a watcher connection first removes it from the map with `takeWatcherConn()`. The loop checks under the lock whether its connection is still the current one.
- **Close and open under one lock:** `scanDevice` (used by `doScan` and the preview scan) closes the watcher connection and opens the device without releasing the lock in between. This way the loop cannot grab the device again.
- **`/config`** reuses the open watcher connection instead of opening the device a second time ("device busy").

```mermaid
%% diagram: scan-vs-watcher
sequenceDiagram
    participant C as Client
    participant D as doScan()
    participant L as saneDeviceMutex
    participant M as watcherConns
    participant W as Watcher loop

    C->>D: POST /scan
    D->>L: Lock
    D->>M: takeWatcherConn(device)
    M-->>D: open connection
    D->>D: conn.Close()
    D->>D: openDevice(), options, ReadImage()
    W->>L: Lock (waits)
    D->>L: Unlock after the scan
    L-->>W: lock acquired
    W->>M: currentWatcherConn() → none
    W->>W: reopen device
```
[Large diagram](diagrams/scan-vs-watcher.svg)

## Events

`events.publish()` distributes to all connected SSE clients. Each client has a channel with 32 slots; if it is full, the event is dropped for that client so the watcher loop never blocks. `beginScan()` assigns a sequential ID and keeps the list of running scans, which new clients receive in the `hello` event.

## Embedding the web UI

- `web/` builds with `outDir: '../src/ui/dist'` into `src/ui/dist/` (not versioned).
- `//go:embed all:ui` embeds `src/ui/`, including `src/ui/README.md` as a placeholder. This lets Go build even without a built UI.
- `registerUI()` checks whether `ui/dist/index.html` exists. Assets under `/ui/assets/` get `Cache-Control: immutable`; all other paths under `/ui/` return `index.html` (SPA fallback).
- `en.json` is additionally bundled into the frontend (`import en from '../../src/locales/en.json'`) so the UI has texts even without `/i18n`.
