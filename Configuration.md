# Configuration

sarah is configured through environment variables only (`loadConfig()` in `src/sarah.go`, fine tuning in `loadSettings()` in `src/settings.go`). What applies per scan or watcher (options, file format, file name) is set in the [[Web-UI]] or via [[API-Reference#scanrequest]] instead.

## Basic settings

| Variable | Type | Default | Meaning |
| :--- | :--- | :--- | :--- |
| `SARAH_PORT` | number | `7575` | HTTP port |
| `SARAH_SCAN_DIR` | path | `scans` | Target folder for the scans (PNG or JPEG), created at startup. For paperless the consume folder or an intermediate folder, see [[Paperless-Integration]] |
| `SARAH_WATCHER_CONFIG` | path | `watchers.json` | File with the saved watchers |
| `SARAH_POST_PROCESS_DIR` | path | `post-process` | Directory of the post-processes including `manifest.json`, created at startup. See [[Post-Processes]] |
| `SARAH_ALLOWED_ORIGINS` | list | empty = `*` | CORS origins, comma separated. Empty or `*` allows all |
| `SARAH_USE_TLS` | bool | `false` | HTTPS instead of HTTP |
| `SARAH_CERT_FILE` | path | – | Certificate, required with `SARAH_USE_TLS=true` |
| `SARAH_KEY_FILE` | path | – | Key, required with `SARAH_USE_TLS=true` |
| `SARAH_UI_ENABLED` | bool | `true` | Serve the web UI at `/ui/`. With `false`, `/i18n` and the redirect from `/` are gone as well |
| `SARAH_LOCALES_DIR` | path | `locales` | Additional language files for the web UI, see [[Languages]] |
| `TZ` | time zone | system | Affects `{date}` and `{time}` in file names |

Bool values are parsed with `strconv.ParseBool` (`true`, `false`, `1`, `0`, `t`, `f` …).

Relative paths are resolved against the working directory, for the systemd service `WorkingDirectory=/home/pi/sarah`.

## Fine tuning

Timings, limits and defaults that used to be fixed in the code (since 2.8.0). Without a value the default applies, so the behaviour is the same as before.

| Variable | Type | Default | Meaning |
| :--- | :--- | :--- | :--- |
| `SARAH_POLL_INTERVAL` | duration | `50ms` | How often the buttons are polled, at least `10ms`. See [[Watchers-and-Buttons#how-buttons-are-detected]] |
| `SARAH_SCAN_COOLDOWN` | duration | `2s` | Pause of the button polling of a device after a watcher scan was triggered |
| `SARAH_BUTTON_COOLDOWN` | duration | `1s` | Debounce of a button without watcher, so a press is reported only once |
| `SARAH_SENSOR_ERROR_LIMIT` | number | `5` | Consecutive read errors after which the connection to the scanner is reopened (1–1000) |
| `SARAH_DISCOVERY_INTERVAL` | duration | `30s` | How often the devices are looked for again while a watcher is paused because its scanner is missing, at least `1s`. See [[Watchers-and-Buttons#missing-devices-and-changing-names]] |
| `SARAH_WATCHER_START_DELAY` | duration | `5s` | Delay at startup before the saved watchers are loaded |
| `SARAH_PREVIEW_RESOLUTION` | number | `75` | Resolution of the preview scan in dpi (10–1200). The driver picks the closest allowed value |
| `SARAH_JPEG_QUALITY` | number | `85` | JPEG quality if a scan or watcher does not set one (1–100). Also the default in the web UI |
| `SARAH_FILENAME_TEMPLATE` | text | `scan_{index}_{date}_{time}` | File name template if a scan or watcher does not set one. Also the placeholder in the web UI. Without `/` and `\` |
| `SARAH_DATE_FORMAT` | Go layout | `20060102` | Format of `{date}`, e.g. `2006-01-02`. Without `/` and `\` |
| `SARAH_TIME_FORMAT` | Go layout | `150405` | Format of `{time}`, e.g. `15-04-05`. Without `/` and `\` |
| `SARAH_FILE_MODE` | octal | `0644` | Permissions of saved scans, e.g. `0664` so paperless may delete them via the group |
| `SARAH_DIR_MODE` | octal | `0755` | Permissions of `SARAH_SCAN_DIR` if sarah creates the folder (an existing folder is left unchanged) |
| `SARAH_EVENTS_PING` | duration | `25s` | Interval of the keep-alive pings in the event stream (`/events`), at least `1s` |

Formats:

| Type | Notation |
| :--- | :--- |
| duration | Go duration like `50ms`, `1.5s`, `2m`, or a plain number in **milliseconds** (`100` = 100 ms) |
| Go layout | The reference time `2006-01-02 15:04:05` in the desired form, see the [Go docs](https://pkg.go.dev/time#Layout) |
| octal | Unix permissions like `0644` or `664` |

sarah sets `SARAH_FILE_MODE` explicitly again after writing (`writeScanFile`), because `os.WriteFile` applies the umask. Under the usual umask `022`, `0664` would otherwise silently become `0644`.

The defaults for web UI fields (JPEG quality, file name template) are served by `GET /defaults` (see [[API-Reference#get-defaults]]), so web UI and service use the same values.

## Errors at startup

An invalid value for `SARAH_PORT`, `SARAH_USE_TLS`, `SARAH_UI_ENABLED` or any of the fine tuning variables makes sarah exit at startup. For the fine tuning, all errors are collected in one message, e.g.:

```
Failed to load configuration: invalid settings: SARAH_POLL_INTERVAL: 5ms is below the minimum of 10ms; SARAH_JPEG_QUALITY: "101" must be a number between 1 and 100
```

This is on purpose: sarah should not silently run with something other than intended. The message is in `journalctl -u sarah`.

## watchers.json

Written by sarah itself (`POST /watch`, `DELETE /watch`, web UI). The key is `device:button`, the value a [[API-Reference#scanrequest]]:

```json
{
  "backend:libusb:001:002:file": {
    "Device": "backend:libusb:001:002",
    "WatchSensor": "file",
    "Filename": "scan_{doc}_{index}_{date}_{time}",
    "NewDoc": true,
    "Format": "jpeg",
    "Quality": 80,
    "PostProcess": "pdf",
    "Options": { "mode": "Color", "resolution": 300, "tl-x": 0, "tl-y": 0, "br-x": 210, "br-y": 297 }
  }
}
```

Older entries without `Format` are treated as PNG, without `PostProcess` they get the default post-process. When saving, sarah writes the format in normal form (`png` or `jpeg`).
