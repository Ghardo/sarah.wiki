# API Reference

Base URL: `http://<host>:7575` (port via `SARAH_PORT`). All responses are JSON unless stated otherwise. Errors come as `{"error": "…"}` or `{"message": "…"}`. Examples to try out are in `rest.http`.

## Overview

| Method | Path | Description |
| :--- | :--- | :--- |
| GET | `/` | Text "Hi, i am sarah. Version: …"; browsers are redirected to `/ui/` when the UI is enabled |
| GET | `/version` | `{"version": "…"}` |
| GET | `/defaults` | Defaults for the web UI (`filenameTemplate`, `jpegQuality`) |
| GET | `/list` | Scanners |
| GET | `/config?device=…` | Options of a scanner |
| POST | `/scan` | Start a scan |
| GET | `/scans/:filename` | Saved file from `SARAH_SCAN_DIR` |
| POST | `/preview` | Preview of the whole bed (always PNG), without a file or post-scan script |
| GET | `/preview/last` | Last scan from memory |
| POST | `/watch` | Create or replace a watcher |
| DELETE | `/watch` | Remove a watcher |
| DELETE | `/watch/all` | Remove all watchers |
| GET | `/watch/list` | List watchers |
| GET | `/events` | Server-Sent Events |
| GET | `/i18n`, `/i18n/:code` | Languages of the web UI (only with the UI enabled) |
| GET | `/ui/*` | Web UI (only with the UI enabled) |

> ⚠️ **Security:** There is no authentication. By default CORS allows all origins (`SARAH_ALLOWED_ORIGINS`).

## General

### GET /defaults

Defaults the [[Web-UI]] shows for new scans and watchers. They come from the environment variables `SARAH_FILENAME_TEMPLATE` and `SARAH_JPEG_QUALITY` (see [[Configuration#fine-tuning]]):

```json
{"filenameTemplate": "scan_{index}_{date}_{time}", "jpegQuality": 85}
```

## Devices

### GET /list

```json
[{"Name": "backend:libusb:001:002", "Vendor": "Vendor", "Model": "Model", "Type": "flatbed scanner"}]
```

Without scanners: `404 {"message": "No devices found."}`.

> **Note:** `/list` calls `sane.Devices()` without `saneDeviceMutex` while the watcher loop accesses the device in parallel. libsane is not thread-safe. This is probably why a device occasionally shows up twice. If there is a second entry with `net:localhost:…` instead, SANE's `net` backend reports the local scanner a second time (`localhost` in `/etc/sane.d/net.conf`).

### GET /config?device=…

List of SANE options (struct `sane.Option` from `github.com/Ghardo/sane`, field names without JSON tags):

```json
{
  "Name": "resolution", "Group": "Scan Mode", "Title": "Scan resolution", "Desc": "…",
  "Type": 1, "Unit": 4, "Length": 1,
  "ConstrSet": [4800, 2400, 1200, 600, 300, 150, 100, 75], "ConstrRange": null,
  "IsActive": true, "IsSettable": true, "IsDetectable": true,
  "IsAutomatic": false, "IsEmulated": false, "IsAdvanced": false
}
```

| Field | Values |
| :--- | :--- |
| `Type` | 0 bool, 1 int, 2 fixed (decimal), 3 string, 4 button |
| `Unit` | 0 none, 1 px, 2 bit, 3 mm, 4 dpi, 5 %, 6 µs |
| `Length` | Number of values (greater than 1 for arrays, e.g. gamma tables) |
| `ConstrSet` | allowed values, or `null` |
| `ConstrRange` | `{"Min", "Max", "Quant"}`, or `null` |

If the watcher currently holds the device open, the options come from that connection. Device not found or busy: `404 {"error": "…"}`.

> **Note:** `/config` only returns the description, not the current values.

## Scanning

### ScanRequest

Shared format for `POST /scan` and `POST /watch`:

| Field | Type | Required | Meaning |
| :--- | :--- | :--- | :--- |
| `Device` | string | yes | SANE device name from `/list` |
| `WatchSensor` | string | for `/watch` | Button from the `Sensors` group, e.g. `file` |
| `Filename` | string | no | File name template, see [[Watchers-and-Buttons#file-names]] |
| `NewDoc` | bool | no | Start a new document (`{doc}` +1, `{index}` to 1) |
| `Format` | string | no | `png` (default, lossless) or `jpeg` (also `jpg`). Case-insensitive |
| `Quality` | int | no | JPEG quality 1–100, without a value `SARAH_JPEG_QUALITY` (default 85). Ignored for PNG |
| `Options` | object | no | Option name → value |

sarah rejects an unknown `Format` or a `Quality` outside 1–100 with `400 {"error": "…"}` before scanning. The file extension (`.png` or `.jpg`) follows from the format. In both formats sarah writes the resolution the driver reports after the options were set (PNG `pHYs`, JPEG JFIF), so converters like img2pdf get the right page size.

Values in `Options` must match the option type: `bool` → `true`/`false`, `int` and `fixed` → number, `string` → text. Options that cannot be set are skipped; unknown options abort the scan with an error.

> **Note:** A wrong JSON type (e.g. `"resolution": "300"`) causes a panic in `doScan`, which gin recovers from. The client then gets a `500` without explanation.

### POST /scan

```json
{
  "Device": "backend:libusb:001:002",
  "Filename": "PreviewScan",
  "Options": {"mode": "Color", "resolution": 300, "tl-x": 0, "tl-y": 0, "br-x": 210, "br-y": 297}
}
```

Response after the scan (blocks until the scan is finished):

```json
{"filename": "PreviewScan.png", "width": 2480, "height": 3507}
```

As JPEG with quality 80:

```json
{"Device": "backend:libusb:001:002", "Format": "jpeg", "Quality": 80, "Options": {"mode": "Color", "resolution": 300}}
```

results in e.g. `{"filename": "scan_5_20261107_221530.jpg", …}`.

The post-scan script then runs in the background. Errors while scanning: `500 {"error": "Internal server error"}`, details in the log.

### GET /scans/:filename

Returns the file as a download as long as it is still in `SARAH_SCAN_DIR`. After the post-scan script it is usually gone (`404`).

### POST /preview

Preview scan for the area selection in the [[Web-UI#scan-area]]. Body as in [[API-Reference#scanrequest]], only `Device` and `Options` (e.g. `mode`, `source`) are used. sarah changes the options before scanning (`previewOptions` in `src/preview.go`):

| Option | Value in the preview |
| :--- | :--- |
| `tl-x`, `tl-y` | device minimum |
| `br-x`, `br-y` | device maximum (whole bed) |
| `resolution` | allowed value closest to `SARAH_PREVIEW_RESOLUTION` (default 75 dpi) |
| `preview` | `true` if the backend has this option |
| all others | as passed |

Response: the image as `image/png`. **No file** is saved, no post-scan script runs and `/preview/last` is not overwritten. Errors: `400` (invalid body, `Device` missing), `500 {"error": "…"}`.

```bash
curl -X POST http://raspberrypi.local:7575/preview \
  -H 'Content-Type: application/json' \
  -d '{"Device":"backend:libusb:001:002","Options":{"mode":"Gray"}}' -o preview.png
```

> **Note:** On a document feeder (ADF) the preview would pull a sheet through. The web UI disables the button then, the API does not check this.

### GET /preview/last

`GET /preview/last` returns the most recently saved scan from memory (`image/png` or `image/jpeg`, depending on the format), regardless of whether it came from a button, the UI or the API. The file name is in the `X-Scan-Filename` header. Before the first scan: `404`.

## Watchers

### POST /watch

[[API-Reference#scanrequest]] with `WatchSensor`. An existing watcher with the same `Device:WatchSensor` is replaced. Response: `{"message": "Watcher started and saved: <device>:<button>"}`. `Format` and `Quality` are validated as for `/scan` (otherwise `400`) and saved in normal form.

### DELETE /watch

```json
{"Device": "backend:libusb:001:002", "WatchSensor": "extra"}
```

Unknown watcher: `404`.

### DELETE /watch/all

Removes all watchers. Without watchers: `404`.

### GET /watch/list

```json
{"active_watchers": [{"config": {"Device": "…", "WatchSensor": "file", "Filename": "…", "NewDoc": true, "Options": {}}, "active": true}]}
```

`active` is `true` if the watcher is active in the running loop (not just stored in `watchers.json`).

## Events (SSE)

`GET /events` keeps the connection open and sends events in the `event:` / `data:` format:

| Event | Data | When |
| :--- | :--- | :--- |
| `hello` | `{"version", "scanning": [scanInfo]}` | right after connecting |
| `scan-started` | `scanInfo` | scan begins |
| `scan-completed` | `scanInfo` with `filename`, `width`, `height` | file saved |
| `scan-failed` | `scanInfo` with `error` | scanning or saving failed |
| `button-pressed` | `{"device", "sensor", "watcher"}` | button detected, `watcher` = whether a watcher exists |
| `watchers-changed` | `{}` | watcher created, changed, deleted |
| `ping` | Unix time | every `SARAH_EVENTS_PING` (default 25 s) |

`scanInfo`:

```json
{"id": 3, "device": "backend:libusb:001:002", "source": "button", "sensor": "file",
 "started": "2026-11-06T17:28:38Z", "filename": "scan_1_1_20261106_172838.png", "width": 2480, "height": 3507}
```

`source` is `button` (watcher), `api` (UI/REST) or `preview` (preview scan). With `preview`, `scan-completed` has no `filename`. The web UI does not show such scans as a result, it only uses them to show the device as busy.

```bash
curl -N http://raspberrypi.local:7575/events
```

If a client cannot keep up (buffer of 32 events), events for it are dropped instead of slowing down the watcher loop.

## Languages

| Path | Response |
| :--- | :--- |
| `GET /i18n` | `[{"code": "de", "name": "Deutsch"}, {"code": "en", "name": "English"}]` |
| `GET /i18n/:code` | Contents of the language file, `404` if unknown, `400` for an invalid code |

See [[Languages]].
