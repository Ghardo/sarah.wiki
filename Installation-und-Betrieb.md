# Installation und Betrieb

## systemd-Dienst

Vorlage: `systemd/sarah.service`

```ini
[Unit]
Description=Sarah Scanner Service
After=network.target

[Service]
Type=simple
User=pi
Group=scanner
WorkingDirectory=/home/pi/sarah
ExecStart=/home/pi/sarah/sarah-pi4
Restart=on-failure
RestartSec=5
Environment="SARAH_PORT=7575"
Environment="SARAH_SCAN_DIR=/home/pi/paperless/consume"
Environment="SARAH_WATCHER_CONFIG=/home/pi/sarah/watchers.json"
Environment="SARAH_ALLOWED_ORIGINS="
Environment="SARAH_USE_TLS=false"
Environment="SARAH_CERT_FILE="
Environment="SARAH_KEY_FILE="
Environment="TZ=UTC"
Environment="SARAH_POST_SCAN_PROCESS=/home/pi/sarah/post-process.sh"

[Install]
WantedBy=multi-user.target
```

Einrichten:

```bash
sudo cp systemd/sarah.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now sarah
```

| Einstellung | Bedeutung |
| :--- | :--- |
| `Group=scanner` | Zugriff auf den USB-Scanner |
| `WorkingDirectory` | Relative Pfade (`watchers.json`, `locales/`) beziehen sich darauf |
| `TZ=UTC` | Zeitzone für `{date}` und `{time}` in Dateinamen, an die eigene anpassen |
| `Restart=on-failure` | Neustart nach Absturz nach 5 s |

Weitere Variablen: [[Konfiguration]]. Die Web-UI ist ohne zusätzlichen Eintrag aktiv, eigene Sprachdateien liest sarah aus `/home/pi/sarah/locales/` (siehe [[Sprachen]]).

> **Hinweis:** Nach dem Start wartet sarah 5 Sekunden, bevor die gespeicherten Watcher geladen werden und der HTTP-Server startet (`initializePersistentWatchers`).

## Herausfinden, wie sarah läuft

```bash
systemctl status sarah
PID=$(pgrep -f sarah-pi4)
cat /proc/$PID/cgroup            # 0::/system.slice/sarah.service → systemd-Dienst
sudo cat /proc/$PID/environ | tr '\0' '\n' | grep -E 'SARAH|TZ'
```

Ohne systemd lässt sich sarah mit `sarah.sh` von Hand starten (setzt Port, Scan-Ordner, TLS und Zeitzone).

## Update und Rückfall

```bash
cd /home/pi/sarah
cp sarah-pi4 sarah-pi4.old                 # Sicherung
mv sarah-pi4.new sarah-pi4                 # neues Binary vorher per scp als .new kopiert
sudo systemctl restart sarah

# zurück zur alten Version
mv sarah-pi4.old sarah-pi4 && sudo systemctl restart sarah
```

`watchers.json` bleibt beim Update erhalten.

## Logs

```bash
journalctl -u sarah -f
```

| Meldung | Bedeutung |
| :--- | :--- |
| `Web UI enabled at /ui/` | Web-UI eingebettet und aktiv |
| `Web UI not available: frontend was not built into this binary` | Binary ohne `mise run ui` gebaut |
| `Web UI disabled (SARAH_UI_ENABLED=false)` | Bewusst abgeschaltet |
| `Initial discovery: Found 1 devices: [...]` | Geräte beim Start des Watcher-Loops |
| `Button Event detected: Device='…', Button='…'` | Taste erkannt |
| `No watcher configured for button '…'` | Taste ohne Watcher |
| `Watcher poll error (…): …` | Gerät nicht erreichbar (nicht angeschlossen, belegt) |
| `INFO: Post-scan script '…' finished successfully` | Post-Scan-Skript ok |

> **Hinweis:** Die Geräteliste des Watcher-Loops wird nur einmal beim Start ermittelt. Ein später angeschlossener Scanner braucht einen Neustart des Dienstes.

> ⚠️ **Sicherheit:** sarah hat keine Anmeldung. Jeder, der den Port erreicht, kann scannen und Watcher ändern. Nur im eigenen Netz betreiben oder hinter einen Reverse-Proxy mit Anmeldung stellen. Bei nginx für `/events` das Puffern abschalten (sarah sendet `X-Accel-Buffering: no`).
