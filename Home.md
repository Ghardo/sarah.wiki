# sarah

sarah ist ein kleiner Dienst für den Raspberry Pi, der SANE-Scanner per REST-API und Web-UI bedienbar macht und die Tasten am Scanner überwacht. Zusammen mit einem Post-Scan-Skript wird daraus ein Dokumenten-Scanner für [paperless-ngx](https://docs.paperless-ngx.com): Taste drücken, und das Dokument landet als PDF in paperless.

## Funktionen

- **Tasten-Watcher:** Pro Scanner-Taste (z. B. `file`, `extra`) ein eigener Scan mit festen Optionen und Dateinamen-Vorlage. Die Watcher bleiben über Neustarts erhalten (`watchers.json`).
- **REST-API:** Geräte und Optionen abfragen, scannen, Watcher verwalten.
- **Web-UI** unter `/ui/` (Vue 3, ins Binary eingebettet, abschaltbar): Scan-Formular aus den Optionen des Geräts, Watcher-Editor, Geräteübersicht.
- **Live-Ereignisse** per Server-Sent Events (`/events`): Tastendruck, Scan gestartet, fertig, fehlgeschlagen.
- **Post-Scan-Skript** nach jedem Scan, z. B. PNG → PDF in den Consume-Ordner von paperless.
- **Sprachen** der Web-UI als JSON-Dateien, zur Laufzeit erweiterbar (eingebaut: Englisch, Deutsch).
- **Ein Binary** für den Pi 4 (arm64), gebaut im Podman-Container.

## Inhalt

| Seite | Inhalt |
| :--- | :--- |
| [[Schnellstart]] | Bauen, auf den Pi bringen, erster Scan |
| [[Paperless-Integration]] | Consume-Ordner, Post-Scan-Skript, Dateinamen, Fehlersuche |
| [[Installation-und-Betrieb]] | systemd-Dienst, Update, Rückfall, Logs |
| [[Konfiguration]] | Alle Umgebungsvariablen |
| [[Watcher-und-Tasten]] | Wie Tasten erkannt werden, Dateinamen-Vorlagen, Zähler |
| [[Web-UI]] | Oberfläche, Live-Anzeige, Abschalten |
| [[Sprachen]] | Sprachdateien ohne Neubau ergänzen |
| [[API-Referenz]] | Alle Endpunkte, Request- und Response-Formate, Ereignisse |
| [[Architektur]] | Aufbau, Sperren, Ereignis-Broker, Einbettung der UI |
| [[Changelog]] | Änderungen aus der Git-Historie |

## Minimalbeispiel

```bash
# Scanner auflisten
curl http://raspberrypi.local:7575/list

# A4 in Farbe mit 300 dpi scannen
curl -X POST http://raspberrypi.local:7575/scan \
  -H 'Content-Type: application/json' \
  -d '{"Device":"backend:libusb:001:002","Options":{"mode":"Color","resolution":300,"tl-x":0,"tl-y":0,"br-x":210,"br-y":297}}'

# Taste „file“ als Watcher einrichten
curl -X POST http://raspberrypi.local:7575/watch \
  -H 'Content-Type: application/json' \
  -d '{"Device":"backend:libusb:001:002","WatchSensor":"file","Filename":"scan_{doc}_{index}_{date}_{time}","NewDoc":true,"Options":{"mode":"Color","resolution":300}}'
```

Oder im Browser: `http://raspberrypi.local:7575/ui/`

## Projektstruktur

```
sarah/
├── src/
│   ├── sarah.go          # main, Konfiguration, REST-Handler, Watcher-Loop, Scan
│   ├── events.go         # Server-Sent Events, laufende Scans
│   ├── ui.go             # Auslieferung der Web-UI, Vorschau des letzten Scans
│   ├── i18n.go           # Sprachdateien (eingebaut + SARAH_LOCALES_DIR)
│   ├── locales/          # en.json, de.json (eingebettet)
│   └── ui/dist/          # gebaute Web-UI (nicht versioniert, eingebettet)
├── web/                  # Vue-3-Quellen der Web-UI (Vite, TypeScript)
├── systemd/sarah.service # Unit für den Pi
├── post-process.sh       # Vorlage für das Post-Scan-Skript (Beispiel im Wiki)
├── Dockerfile            # Builder-Image (Debian Bookworm, arm64-Cross-Compiler)
├── build-pi.sh           # Build im Builder-Container
├── mise.toml             # Werkzeuge und Tasks (builder, ui, build)
├── sarah.sh              # Start von Hand (Alternative zu systemd)
└── rest.http             # Beispiel-Requests
```
