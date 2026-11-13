# sarah

**sarah** – **SA**ne **R**est **A**pi (the *h* is just there to make it readable)

sarah is a small service, mainly for the Raspberry Pi, that makes SANE scanners usable through a REST API and a web UI, and watches the buttons on the scanner. Combined with a post-process it turns into a document scanner for [paperless-ngx](https://docs.paperless-ngx.com): press a button and the document ends up in paperless as a PDF.

> **Testers welcome:** sarah has been tested with a Canon CanoScan LiDE 220 (scanning and buttons) and a Canon PIXMA MG2500 (scanning; its buttons are copy buttons the printer handles itself). If you run it with another scanner (or another board than a Raspberry Pi 4), please open an issue and tell whether scanning and the buttons work. How to collect the details: [[Reporting-Scanner-Problems]].

## Features

- **Button watchers:** a dedicated scan with fixed options and a file name template per scanner button (e.g. `file`, `extra`). Watchers survive restarts (`watchers.json`).
- **REST API:** query devices and options, scan, manage watchers.
- **PNG or JPEG** per scan and watcher, JPEG with adjustable quality. The resolution is stored in the file, so PDFs get the right page size.
- **Web UI** at `/ui/` (Vue 3, embedded in the binary, can be disabled): scan form built from the device options, scan area as a rectangle over a preview scan, watcher editor, post-processes, device overview.
- **Live events** via Server-Sent Events (`/events`): button pressed, scan started, finished, failed, result of the post-process.
- **Post-processes** after every scan: any number of executable files (script or binary), one selectable per scan and watcher, one as the default. Managed with download/upload in the web UI. Example for image → PDF into the paperless consume folder (img2pdf or ImageMagick) in the wiki.
- **Fine tuning** such as the button poll interval, cooldowns, defaults and file permissions via environment variables.
- **Languages** of the web UI as JSON files, extensible at runtime (built in: English, German).
- **A single binary** per architecture (arm64 for Pi 3/4/5 64-bit, armv7 for 32-bit Raspberry Pi OS, amd64 for x86 Linux), built in a Docker or Podman container.

## Contents

| Page | Contents |
| :--- | :--- |
| [[Quick-Start]] | Build, deploy to the Pi, first scan |
| [[Paperless-Integration]] | Consume folder, PDF post-process, file names, troubleshooting |
| [[Installation-and-Operation]] | systemd service, update, rollback, logs |
| [[Configuration]] | All environment variables, fine tuning |
| [[Post-Processes]] | manifest.json, selection, environment variables, PATH, migrating from `SARAH_POST_SCAN_PROCESS` |
| [[Watchers-and-Buttons]] | How buttons are detected, file name templates, counters |
| [[Web-UI]] | User interface, live display, disabling it |
| [[Languages]] | Adding language files without rebuilding |
| [[API-Reference]] | All endpoints, request and response formats, events |
| [[Architecture]] | Structure, locking, event broker, UI embedding |
| [[Reporting-Scanner-Problems]] | Diagnostics script, button test, SANE debug log, issue template |
| [[Changelog]] | Changes from the project history |

## Minimal example

```bash
# list scanners
curl http://raspberrypi.local:7575/list

# scan A4 in color at 300 dpi
curl -X POST http://raspberrypi.local:7575/scan \
  -H 'Content-Type: application/json' \
  -d '{"Device":"backend:libusb:001:002","Options":{"mode":"Color","resolution":300,"tl-x":0,"tl-y":0,"br-x":210,"br-y":297}}'

# set up the "file" button as a watcher
curl -X POST http://raspberrypi.local:7575/watch \
  -H 'Content-Type: application/json' \
  -d '{"Device":"backend:libusb:001:002","WatchSensor":"file","Filename":"scan_{doc}_{index}_{date}_{time}","NewDoc":true,"Options":{"mode":"Color","resolution":300}}'
```

Or in the browser: `http://raspberrypi.local:7575/ui/`

## Project structure

```
sarah/
├── src/
│   ├── sarah.go          # main, configuration, REST handlers, watcher loop, scan
│   ├── devices.go        # device registry (changing names, missing devices), buttons
│   ├── settings.go       # fine tuning from the environment, GET /defaults
│   ├── format.go         # PNG/JPEG, dpi in the metadata
│   ├── events.go         # Server-Sent Events, running scans
│   ├── postprocess.go    # post-processes: manifest.json, execution, /post-process
│   ├── preview.go        # preview scan for the area selection
│   ├── ui.go             # serving the web UI, preview of the last scan
│   ├── i18n.go           # language files (built in + SARAH_LOCALES_DIR)
│   ├── locales/          # en.json, de.json (embedded)
│   └── ui/dist/          # built web UI (not versioned, embedded)
├── web/                  # Vue 3 sources of the web UI (Vite, TypeScript)
├── systemd/sarah.service # unit (template for the Pi)
├── scripts/
│   └── sarah-diagnostics.sh # report for scanner problems, see Reporting-Scanner-Problems
├── .github/ISSUE_TEMPLATE/  # issue form "Scanner report"
├── post-process/         # post-processes (SARAH_POST_PROCESS_DIR)
│   ├── manifest.json     # metadata, default
│   └── post-process.sh   # default "Example", does nothing
├── Dockerfile            # builder image per target (Debian Bookworm, cross compiler, libsane-dev)
├── build.sh              # build inside the builder container → dist/sarah-linux-<target>
├── mise.toml             # tools and tasks (ui, vendor, builder:<target>, build:<target>, build)
├── sarah.sh              # manual start (alternative to systemd)
└── rest.http             # example requests
```
