# API-Referenz

Basis-URL: `http://<host>:7575` (Port über `SARAH_PORT`). Alle Antworten sind JSON, sofern nicht anders angegeben. Fehler kommen als `{"error": "…"}` bzw. `{"message": "…"}`. Beispiele zum Ausprobieren stehen in `rest.http`.

## Übersicht

| Methode | Pfad | Beschreibung |
| :--- | :--- | :--- |
| GET | `/` | Text „Hi, i am sarah. Version: …“; Browser werden bei aktiver UI nach `/ui/` umgeleitet |
| GET | `/version` | `{"version": "…"}` |
| GET | `/list` | Scanner |
| GET | `/config?device=…` | Optionen eines Scanners |
| POST | `/scan` | Scan starten |
| GET | `/scans/:filename` | Gespeicherte Datei aus `SARAH_SCAN_DIR` |
| GET | `/preview/last` | Letzter Scan aus dem Speicher |
| POST | `/watch` | Watcher anlegen oder ersetzen |
| DELETE | `/watch` | Watcher entfernen |
| DELETE | `/watch/all` | Alle Watcher entfernen |
| GET | `/watch/list` | Watcher auflisten |
| GET | `/events` | Server-Sent Events |
| GET | `/i18n`, `/i18n/:code` | Sprachen der Web-UI (nur bei aktiver UI) |
| GET | `/ui/*` | Web-UI (nur bei aktiver UI) |

> ⚠️ **Sicherheit:** Es gibt keine Anmeldung. CORS erlaubt standardmäßig alle Origins (`SARAH_ALLOWED_ORIGINS`).

## Geräte

### GET /list

```json
[{"Name": "backend:libusb:001:002", "Vendor": "Hersteller", "Model": "Modell", "Type": "flatbed scanner"}]
```

Ohne Scanner: `404 {"message": "No devices found."}`.

### GET /config?device=…

Liste der SANE-Optionen (Struktur `sane.Option` aus `github.com/Ghardo/sane`, Feldnamen ohne JSON-Tags):

```json
{
  "Name": "resolution", "Group": "Scan Mode", "Title": "Scan resolution", "Desc": "…",
  "Type": 1, "Unit": 4, "Length": 1,
  "ConstrSet": [4800, 2400, 1200, 600, 300, 150, 100, 75], "ConstrRange": null,
  "IsActive": true, "IsSettable": true, "IsDetectable": true,
  "IsAutomatic": false, "IsEmulated": false, "IsAdvanced": false
}
```

| Feld | Werte |
| :--- | :--- |
| `Type` | 0 bool, 1 int, 2 fixed (Kommazahl), 3 string, 4 button |
| `Unit` | 0 ohne, 1 px, 2 bit, 3 mm, 4 dpi, 5 %, 6 µs |
| `Length` | Anzahl Werte (größer 1 bei Arrays, z. B. Gamma-Tabellen) |
| `ConstrSet` | erlaubte Werte, oder `null` |
| `ConstrRange` | `{"Min", "Max", "Quant"}`, oder `null` |

Hält der Watcher das Gerät gerade offen, kommen die Optionen dieser Verbindung. Gerät nicht gefunden oder belegt: `404 {"error": "…"}`.

> **Hinweis:** `/config` liefert nur die Beschreibung, keine aktuellen Werte.

## Scannen

### ScanRequest

Gemeinsames Format für `POST /scan` und `POST /watch`:

| Feld | Typ | Pflicht | Bedeutung |
| :--- | :--- | :--- | :--- |
| `Device` | string | ja | SANE-Gerätename aus `/list` |
| `WatchSensor` | string | bei `/watch` | Taste aus der Gruppe `Sensors`, z. B. `file` |
| `Filename` | string | nein | Dateinamen-Vorlage, siehe [[Watcher-und-Tasten#dateinamen]] |
| `NewDoc` | bool | nein | Neues Dokument beginnen (`{doc}` +1, `{index}` auf 1) |
| `Options` | Objekt | nein | Optionsname → Wert |

Werte in `Options` müssen zum Typ der Option passen: `bool` → `true`/`false`, `int` und `fixed` → Zahl, `string` → Text. Nicht setzbare Optionen werden übersprungen, unbekannte Optionen brechen den Scan mit Fehler ab.

> **Hinweis:** Ein falscher JSON-Typ (z. B. `"resolution": "300"`) führt zu einer Panic in `doScan`, die gin abfängt. Der Client bekommt dann `500` ohne Erklärung.

### POST /scan

```json
{
  "Device": "backend:libusb:001:002",
  "Filename": "PreviewScan",
  "Options": {"mode": "Color", "resolution": 300, "tl-x": 0, "tl-y": 0, "br-x": 210, "br-y": 297}
}
```

Antwort nach dem Scan (blockiert, bis der Scan fertig ist):

```json
{"filename": "PreviewScan.png", "width": 2480, "height": 3507}
```

Danach läuft das Post-Scan-Skript im Hintergrund. Fehler beim Scannen: `500 {"error": "Internal server error"}`, Details im Log.

### GET /scans/:filename

Liefert die Datei als Download, solange sie noch in `SARAH_SCAN_DIR` liegt. Nach dem Post-Scan-Skript ist sie meist weg (`404`).

### Vorschau

`GET /preview/last` liefert den zuletzt gespeicherten Scan als `image/png` aus dem Speicher, egal ob er über Taste, UI oder API kam. Der Dateiname steht im Header `X-Scan-Filename`. Vor dem ersten Scan: `404`.

## Watcher

### POST /watch

[[API-Referenz#scanrequest]] mit `WatchSensor`. Ein vorhandener Watcher mit gleichem `Device:WatchSensor` wird ersetzt. Antwort: `{"message": "Watcher started and saved: <Gerät>:<Taste>"}`.

### DELETE /watch

```json
{"Device": "backend:libusb:001:002", "WatchSensor": "extra"}
```

Unbekannter Watcher: `404`.

### DELETE /watch/all

Entfernt alle Watcher. Ohne Watcher: `404`.

### GET /watch/list

```json
{"active_watchers": [{"config": {"Device": "…", "WatchSensor": "file", "Filename": "…", "NewDoc": true, "Options": {}}, "active": true}]}
```

`active` ist `true`, wenn der Watcher im laufenden Loop aktiv ist (nicht nur in `watchers.json` steht).

## Ereignisse (SSE)

`GET /events` hält die Verbindung offen und schickt Ereignisse im Format `event:` / `data:`:

| Ereignis | Daten | Wann |
| :--- | :--- | :--- |
| `hello` | `{"version", "scanning": [scanInfo]}` | direkt nach dem Verbinden |
| `scan-started` | `scanInfo` | Scan beginnt |
| `scan-completed` | `scanInfo` mit `filename`, `width`, `height` | Datei gespeichert |
| `scan-failed` | `scanInfo` mit `error` | Scan oder Speichern fehlgeschlagen |
| `button-pressed` | `{"device", "sensor", "watcher"}` | Taste erkannt, `watcher` = ob ein Watcher existiert |
| `watchers-changed` | `{}` | Watcher angelegt, geändert, gelöscht |
| `ping` | Unix-Zeit | alle 25 s |

`scanInfo`:

```json
{"id": 3, "device": "backend:libusb:001:002", "source": "button", "sensor": "file",
 "started": "2026-11-06T17:28:38Z", "filename": "scan_1_1_20261106_172838.png", "width": 2480, "height": 3507}
```

`source` ist `button` (Watcher) oder `api` (UI/REST).

```bash
curl -N http://raspberrypi.local:7575/events
```

Kommt ein Client nicht hinterher (Puffer 32 Ereignisse), werden Ereignisse für ihn verworfen, statt den Watcher-Loop zu bremsen.

## Sprachen

| Pfad | Antwort |
| :--- | :--- |
| `GET /i18n` | `[{"code": "de", "name": "Deutsch"}, {"code": "en", "name": "English"}]` |
| `GET /i18n/:code` | Inhalt der Sprachdatei, `404` wenn unbekannt, `400` bei ungültigem Code |

Siehe [[Sprachen]].
