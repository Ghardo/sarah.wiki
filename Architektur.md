# Architektur

sarah ist ein einzelnes Go-Programm (Paket `main` in `src/`) mit gin als HTTP-Server und `github.com/Ghardo/sane` (cgo-Bindung an `libsane`). Die Web-UI wird beim Bauen erzeugt und eingebettet.

## Module

```mermaid
%% diagram: architektur-module
flowchart LR
    subgraph web["web/ (Vue 3, Vite)"]
        app["App.vue<br>Views, Komponenten"]
        apits["api.ts"]
        evts["events.ts<br>EventSource"]
        i18nts["i18n.ts"]
    end
    subgraph src["src/ (Go, Paket main)"]
        sarah["sarah.go<br>main, REST, Watcher-Loop, doScan"]
        events["events.go<br>eventBroker, scanInfo"]
        ui["ui.go<br>/ui/, /preview/last"]
        i18n["i18n.go<br>/i18n"]
        locales[("locales/*.json")]
        dist[("ui/dist")]
    end
    sane["github.com/Ghardo/sane<br>cgo → libsane"]
    scanner(["USB-Scanner"])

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
    sarah --> sane --> scanner
```
[Diagramm in groß](diagrams/architektur-module.svg)

Den Weg vom Scan über `SARAH_SCAN_DIR` und das Post-Scan-Skript bis paperless zeigt [[Paperless-Integration#datenfluss]].

| Datei | Aufgabe |
| :--- | :--- |
| `src/sarah.go` | `main`, `loadConfig`, Routen, REST-Handler, `globalWatcherLoop`, `doScan`, `generateFilename`, `watchers.json` |
| `src/events.go` | `eventBroker` (SSE), `beginScan` / `done` / `fail`, laufende Scans |
| `src/ui.go` | Einbettung `//go:embed all:ui`, Auslieferung `/ui/*` mit SPA-Fallback, `storeLastScan` / `/preview/last` |
| `src/i18n.go` | Einbettung `//go:embed locales/*.json`, `/i18n` und `/i18n/:code` mit `SARAH_LOCALES_DIR` |

## Start

```mermaid
%% diagram: start-ablauf
sequenceDiagram
    participant M as main()
    participant S as libsane
    participant W as globalWatcherLoop
    participant H as gin

    M->>M: loadConfig(), SARAH_SCAN_DIR anlegen
    M->>S: sane.Init()
    M->>M: initializePersistentWatchers() (5 s warten, watchers.json laden)
    M->>W: go globalWatcherLoop()
    W->>S: sane.Devices() einmalig
    M->>H: Routen, ggf. registerUI() und registerLocales()
    M->>H: Run() bzw. RunTLS()
```
[Diagramm in groß](diagrams/start-ablauf.svg)

## Sperren

Der Watcher-Loop hält pro Gerät eine Verbindung offen (`watcherConns`). Scans über die API brauchen das Gerät exklusiv. Zwei Mutexe regeln das:

| Mutex | Schützt |
| :--- | :--- |
| `saneDeviceMutex` | jeden Zugriff auf libsane-Verbindungen (öffnen, lesen, scannen, schließen) |
| `watcherConnMutex` | die Map `watcherConns` |

Regeln (seit Commit `8c798aa`):

- **Feste Reihenfolge:** immer erst `saneDeviceMutex`, dann `watcherConnMutex`. Hilfsfunktionen `currentWatcherConn()` und `takeWatcherConn()` setzen voraus, dass `saneDeviceMutex` gehalten wird.
- **Keine geschlossenen Verbindungen benutzen:** Wer eine Watcher-Verbindung schließt, nimmt sie vorher mit `takeWatcherConn()` aus der Map. Der Loop prüft unter dem Lock, ob seine Verbindung noch die aktuelle ist.
- **Schließen und Öffnen unter einem Lock:** `doScan` schließt die Watcher-Verbindung und öffnet das Gerät, ohne den Lock dazwischen freizugeben. So kann der Loop das Gerät nicht wieder belegen.
- **`/config`** nutzt die offene Watcher-Verbindung, statt ein zweites Mal zu öffnen („device busy“).

```mermaid
%% diagram: scan-vs-watcher
sequenceDiagram
    participant C as Client
    participant D as doScan()
    participant L as saneDeviceMutex
    participant M as watcherConns
    participant W as Watcher-Loop

    C->>D: POST /scan
    D->>L: Lock
    D->>M: takeWatcherConn(Gerät)
    M-->>D: offene Verbindung
    D->>D: conn.Close()
    D->>D: openDevice(), Optionen, ReadImage()
    W->>L: Lock (wartet)
    D->>L: Unlock nach dem Scan
    L-->>W: Lock erhalten
    W->>M: currentWatcherConn() → keine
    W->>W: Gerät neu öffnen
```
[Diagramm in groß](diagrams/scan-vs-watcher.svg)

## Ereignisse

`events.publish()` verteilt an alle verbundenen SSE-Clients. Jeder Client hat einen Kanal mit 32 Plätzen; ist er voll, wird das Ereignis für diesen Client verworfen, damit der Watcher-Loop nie blockiert. `beginScan()` vergibt eine fortlaufende ID und führt die Liste laufender Scans, die neue Clients im `hello`-Ereignis bekommen.

## Web-UI einbetten

- `web/` baut mit `outDir: '../src/ui/dist'` nach `src/ui/dist/` (nicht versioniert).
- `//go:embed all:ui` bettet `src/ui/` ein, inklusive `src/ui/README.md` als Platzhalter. Dadurch baut Go auch ohne gebaute UI.
- `registerUI()` prüft, ob `ui/dist/index.html` vorhanden ist. Assets unter `/ui/assets/` bekommen `Cache-Control: immutable`, alle anderen Pfade unter `/ui/` liefern `index.html` (SPA-Fallback).
- `en.json` wird zusätzlich ins Frontend gebündelt (`import en from '../../src/locales/en.json'`), damit die UI auch ohne `/i18n` Texte hat.
