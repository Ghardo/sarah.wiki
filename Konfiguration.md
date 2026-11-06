# Konfiguration

sarah wird nur über Umgebungsvariablen konfiguriert (`loadConfig()` in `src/sarah.go`).

| Variable | Typ | Standard | Bedeutung |
| :--- | :--- | :--- | :--- |
| `SARAH_PORT` | Zahl | `7575` | HTTP-Port |
| `SARAH_SCAN_DIR` | Pfad | `scans` | Zielordner der PNGs, wird beim Start angelegt. Für paperless der Consume-Ordner, siehe [[Paperless-Integration]] |
| `SARAH_WATCHER_CONFIG` | Pfad | `watchers.json` | Datei mit den gespeicherten Watchern |
| `SARAH_POST_SCAN_PROCESS` | Pfad | – | Skript nach jedem Scan, bekommt `SARAH_SCAN_DIR` und `SARAH_SCAN_FILENAME` |
| `SARAH_ALLOWED_ORIGINS` | Liste | leer = `*` | CORS-Origins, kommagetrennt. Leer oder `*` erlaubt alle |
| `SARAH_USE_TLS` | Bool | `false` | HTTPS statt HTTP |
| `SARAH_CERT_FILE` | Pfad | – | Zertifikat, Pflicht bei `SARAH_USE_TLS=true` |
| `SARAH_KEY_FILE` | Pfad | – | Schlüssel, Pflicht bei `SARAH_USE_TLS=true` |
| `SARAH_UI_ENABLED` | Bool | `true` | Web-UI unter `/ui/` ausliefern. Bei `false` fehlen auch `/i18n` und die Weiterleitung von `/` |
| `SARAH_LOCALES_DIR` | Pfad | `locales` | Zusätzliche Sprachdateien für die Web-UI, siehe [[Sprachen]] |
| `TZ` | Zeitzone | System | Wirkt auf `{date}` und `{time}` in Dateinamen |

Bool-Werte werden mit `strconv.ParseBool` gelesen (`true`, `false`, `1`, `0`, `t`, `f` …). Ein ungültiger Wert für `SARAH_PORT`, `SARAH_USE_TLS` oder `SARAH_UI_ENABLED` beendet sarah beim Start mit einer Fehlermeldung.

Relative Pfade beziehen sich auf das Arbeitsverzeichnis, beim systemd-Dienst `WorkingDirectory=/home/pi/sarah`.

## watchers.json

Wird von sarah selbst geschrieben (`POST /watch`, `DELETE /watch`, Web-UI). Schlüssel ist `Gerät:Taste`, Wert ein [[API-Referenz#scanrequest]]:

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
