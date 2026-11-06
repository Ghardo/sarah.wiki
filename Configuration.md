# Configuration

sarah is configured through environment variables only (`loadConfig()` in `src/sarah.go`).

| Variable | Type | Default | Meaning |
| :--- | :--- | :--- | :--- |
| `SARAH_PORT` | number | `7575` | HTTP port |
| `SARAH_SCAN_DIR` | path | `scans` | Target folder for the PNGs, created at startup. For paperless this is the consume folder, see [[Paperless-Integration]] |
| `SARAH_WATCHER_CONFIG` | path | `watchers.json` | File with the saved watchers |
| `SARAH_POST_SCAN_PROCESS` | path | – | Script run after every scan, receives `SARAH_SCAN_DIR` and `SARAH_SCAN_FILENAME` |
| `SARAH_ALLOWED_ORIGINS` | list | empty = `*` | CORS origins, comma separated. Empty or `*` allows all |
| `SARAH_USE_TLS` | bool | `false` | HTTPS instead of HTTP |
| `SARAH_CERT_FILE` | path | – | Certificate, required with `SARAH_USE_TLS=true` |
| `SARAH_KEY_FILE` | path | – | Key, required with `SARAH_USE_TLS=true` |
| `SARAH_UI_ENABLED` | bool | `true` | Serve the web UI at `/ui/`. With `false`, `/i18n` and the redirect from `/` are gone as well |
| `SARAH_LOCALES_DIR` | path | `locales` | Additional language files for the web UI, see [[Languages]] |
| `TZ` | time zone | system | Affects `{date}` and `{time}` in file names |

Bool values are parsed with `strconv.ParseBool` (`true`, `false`, `1`, `0`, `t`, `f` …). An invalid value for `SARAH_PORT`, `SARAH_USE_TLS` or `SARAH_UI_ENABLED` makes sarah exit at startup with an error message.

Relative paths are resolved against the working directory, for the systemd service `WorkingDirectory=/home/pi/sarah`.

## watchers.json

Written by sarah itself (`POST /watch`, `DELETE /watch`, web UI). The key is `device:button`, the value a [[API-Reference#scanrequest]]:

```json
{
  "backend:libusb:001:002:file": {
    "Device": "backend:libusb:001:002",
    "WatchSensor": "file",
    "Filename": "scan_{doc}_{index}_{date}_{time}",
    "NewDoc": true,
    "Options": { "mode": "Color", "resolution": 300, "tl-x": 0, "tl-y": 0, "br-x": 210, "br-y": 297 }
  }
}
```
