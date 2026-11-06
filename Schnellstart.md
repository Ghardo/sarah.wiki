# Schnellstart

## Voraussetzungen

| Werkzeug | Wofür |
| :--- | :--- |
| [mise](https://mise.jdx.dev) | Go 1.27, Node 24, pnpm 10 laut `mise.toml`, Tasks |
| Podman | Builder-Image für den Pi (Cross-Compile mit cgo gegen `libsane`) |
| Raspberry Pi 4 mit Raspberry Pi OS (Bookworm, arm64) | Zielsystem, `libsane` installiert |

> **Hinweis:** Das Builder-Image basiert auf Debian Bookworm, damit die glibc des Binarys zu Raspberry Pi OS Bookworm passt.

## Bauen

```bash
mise run builder   # einmalig: Builder-Image sarah-builder erstellen
mise run build     # Web-UI bauen, dann sarah-pi4 im Container erzeugen
```

| Task | Macht |
| :--- | :--- |
| `mise run builder` | `podman build -t sarah-builder .` |
| `mise run ui` | `pnpm install --frozen-lockfile` und `pnpm build` in `web/`, Ergebnis in `src/ui/dist/` |
| `mise run build` | `ui`, danach `build-pi.sh` im Container: `go mod vendor` und `go build -mod=vendor` → `sarah-pi4` |

Wird das Binary ohne vorher gebaute Web-UI erzeugt, läuft es trotzdem; `/ui/` ist dann nicht verfügbar und sarah loggt „Web UI not available“.

## Auf den Pi bringen

Der Dienst läuft als systemd-Unit `sarah.service` aus `/home/pi/sarah/` (siehe [[Installation-und-Betrieb]]).

```powershell
scp sarah-pi4 pi@raspberrypi.local:/home/pi/sarah/sarah-pi4.new
```

```bash
cd /home/pi/sarah
cp sarah-pi4 sarah-pi4.old
chmod +x sarah-pi4.new && mv sarah-pi4.new sarah-pi4
sudo systemctl restart sarah
journalctl -u sarah -n 30 --no-pager
```

> **Hinweis:** Erst unter neuem Namen kopieren und dann umbenennen. Eine laufende Programmdatei lässt sich nicht direkt überschreiben („Text file busy“).

## Erster Scan

1. `http://raspberrypi.local:7575/ui/` öffnen.
2. Unter **Scannen** Format (z. B. A4), Modus und Auflösung wählen, **Scannen** klicken.
3. Unter **Watcher** → **Neuer Watcher** eine Taste am Scanner drücken, sie wird automatisch ausgewählt. Optionen und Dateinamen-Vorlage festlegen, speichern.
4. Für den Weg in paperless das Post-Scan-Skript einrichten: [[Paperless-Integration]].

## Web-UI entwickeln

```bash
cd web
SARAH_API=http://raspberrypi.local:7575 pnpm dev
```

Der Vite-Dev-Server leitet die API-Pfade (`/version`, `/list`, `/config`, `/scan`, `/watch`, `/preview`, `/events`, `/i18n`) an die angegebene sarah-Instanz weiter. Ohne `SARAH_API` ist das Ziel `http://localhost:7575`.

> **Hinweis:** `typescript` ist auf 6.x festgelegt, weil `vue-tsc` mit TypeScript 7 (native Go-Version) noch nicht läuft.
