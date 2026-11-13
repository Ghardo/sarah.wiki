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
| POST | `/preview` | Preview of the whole bed (always PNG), without a file or post-process |
| GET | `/preview/last` | Last scan from memory |
| POST | `/watch` | Create or replace a watcher |
| DELETE | `/watch` | Remove a watcher |
| DELETE | `/watch/all` | Remove all watchers |
| GET | `/watch/list` | List watchers |
| GET | `/post-process` | List post-processes |
| POST | `/post-process` | Create a post-process |
| PUT / DELETE | `/post-process/:id` | Update / delete a post-process including its file |
| GET / PUT | `/post-process/:id/file` | Download / upload the file |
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

`/list` runs a new discovery (`discoverDevices()`) under `saneDeviceMutex`. If the lock is not free within one second (a scan is running), it answers with the result of the last discovery. Devices that sarah holds open keep the name under which they can be opened, see [[Watchers-and-Buttons#missing-devices-and-changing-names]].

> **Note:** If a device shows up a second time with `net:localhost:…`, SANE's `net` backend reports the local scanner again (`localhost` in `/etc/sane.d/net.conf`).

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
| `WatchSensor` | string | for `/watch` | Button from the `Sensors` group (e.g. `file`) or from the `Buttons` group (pixma: `button-1`, `button-2`) |
| `Filename` | string | no | File name template, see [[Watchers-and-Buttons#file-names]] |
| `NewDoc` | bool | no | Start a new document (`{doc}` +1, `{index}` to 1) |
| `Format` | string | no | `png` (default, lossless) or `jpeg` (also `jpg`). Case-insensitive |
| `Quality` | int | no | JPEG quality 1–100, without a value `SARAH_JPEG_QUALITY` (default 85). Ignored for PNG |
| `PostProcess` | string | no | ID of a post-process (see [[Post-Processes]]), `none` for none, omitted for the default |
| `Options` | object | no | Option name → value |
| `DeviceVendor`, `DeviceModel` | string | no | Set by sarah when a watcher is saved, to find the device again under a new name. Ignored for `/scan` |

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

The selected post-process then runs in the background, the response does not wait for it. Errors while scanning: `500 {"error": "Internal server error"}`, details in the log.

### GET /scans/:filename

Returns the file as a download as long as it is still in `SARAH_SCAN_DIR`. After the post-process it is usually gone (`404`).

### POST /preview

Preview scan for the area selection in the [[Web-UI#scan-area]]. Body as in [[API-Reference#scanrequest]], only `Device` and `Options` (e.g. `mode`, `source`) are used. sarah changes the options before scanning (`previewOptions` in `src/preview.go`):

| Option | Value in the preview |
| :--- | :--- |
| `tl-x`, `tl-y` | device minimum |
| `br-x`, `br-y` | device maximum (whole bed) |
| `resolution` | allowed value closest to `SARAH_PREVIEW_RESOLUTION` (default 75 dpi) |
| `preview` | `true` if the backend has this option |
| all others | as passed |

Response: the image as `image/png`. **No file** is saved, no post-process runs and `/preview/last` is not overwritten. Errors: `400` (invalid body, `Device` missing), `500 {"error": "…"}`.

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
{"active_watchers": [{"config": {"Device": "…", "WatchSensor": "file", "Filename": "…", "NewDoc": true, "Options": {}, "DeviceVendor": "Canon", "DeviceModel": "LiDE 220"}, "active": true, "device_present": true}]}
```

`active` is `true` if the watcher is active in the running loop (not just stored in `watchers.json`). `device_present` is `false` while the scanner is missing; the watcher is paused until it is back.

## Post-processes

Background and behaviour: [[Post-Processes]]. An entry in lists and responses:

```json
{"id": "example", "name": "Example", "description": "…", "default": true, "file": "post-process.sh",
 "size": 845, "modified": "2026-11-12T13:00:00+01:00", "executable": true}
```

| Field | Meaning |
| :--- | :--- |
| `id`, `name`, `description`, `default`, `file` | as in `manifest.json` |
| `size`, `modified` | size and modification time of the file |
| `executable` | the file has an execute permission |
| `missing` | `true` if `file` is set but the file is missing |

After every change sarah sends `post-processes-changed`.

### GET /post-process

```json
{"dir": "/home/pi/sarah/post-process", "processes": [ … ]}
```

### POST /post-process

```json
{"name": "PDF", "description": "image → PDF", "default": true}
```

`name` is required (otherwise `400`). sarah assigns the ID (8 hex characters). Response `201` with the new entry, still without a file. `default: true` removes the default from all other entries.

### PUT /post-process/:id

Body as for `POST`, replaces name, description and default. `default: false` only removes the default from this entry. Unknown ID: `404`.

### DELETE /post-process/:id

Removes the entry and its file. Scans and watchers still selecting it then run without post-process (warning in the log), the web UI sets their selection to the default the next time they are opened.

### GET /post-process/:id/file

The file as a download (`Content-Disposition` with the file name). Without a file: `404`.

### PUT /post-process/:id/file

Multipart upload with the field `file`. Replaces the existing file, sets `0755` and stores the file name in the manifest. If the old file had a different name, it is deleted.

```bash
curl -X PUT http://raspberrypi.local:7575/post-process/example/file -F file=@to-pdf.sh
```

| Error | Reason |
| :--- | :--- |
| `400` | field `file` missing, invalid name (starting with `.`, `manifest.json`) |
| `404` | unknown ID |
| `409` | another entry already uses a file with this name |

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
| `post-processes-changed` | `{}` | post-process created, changed, deleted, file uploaded |
| `post-process-finished` | `{"id", "name", "filename", "ok", "error", "output"}` | post-process finished. `output` = last 4000 characters of stdout/stderr |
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
