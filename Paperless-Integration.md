# Paperless-Integration

sarah ist als Zulieferer für [paperless-ngx](https://docs.paperless-ngx.com) gedacht: Ein Druck auf eine Taste am Scanner reicht, und das Dokument landet als PDF in paperless. sarah selbst kennt paperless nicht. Die Verbindung entsteht über zwei Dinge:

1. **`SARAH_SCAN_DIR` zeigt auf den Consume-Ordner** von paperless (oder einen Zwischenordner).
2. **Ein Post-Scan-Skript** (`SARAH_POST_SCAN_PROCESS`) wandelt die PNG von sarah in ein PDF um und legt sie dort ab, wo paperless sie abholt.

## Datenfluss

```mermaid
%% diagram: paperless-datenfluss
flowchart LR
    taste(["Taste am Scanner"]) --> watcher["sarah<br>Watcher-Loop"]
    ui(["Web-UI / REST<br>POST /scan"]) --> scan
    watcher --> scan["doScan()<br>SANE-Scan"]
    scan --> png["PNG in<br>SARAH_SCAN_DIR"]
    png --> script["post-process.sh<br>(SARAH_POST_SCAN_PROCESS)"]
    script -->|"convert PNG → PDF"| consume["PDF im<br>Consume-Ordner"]
    consume --> paperless(["paperless-ngx<br>Consumer"])
    script -->|"bei Erfolg"| rm["PNG löschen"]
```
[Diagramm in groß](diagrams/paperless-datenfluss.svg)

## Ablauf eines Tasten-Scans

```mermaid
%% diagram: paperless-ablauf
sequenceDiagram
    participant S as Scanner
    participant W as sarah Watcher-Loop
    participant D as doScan()
    participant F as SARAH_SCAN_DIR
    participant P as post-process.sh
    participant N as paperless-ngx

    W->>S: Sensor-Optionen abfragen (alle 50 ms)
    S-->>W: Taste „file“ gedrückt
    W->>W: Watcher für Gerät:file vorhanden?
    W->>S: Watcher-Verbindung schließen
    W->>D: executeWatchedScan() als Goroutine
    D->>S: Optionen setzen, ReadImage()
    S-->>D: Bild
    D->>F: PNG schreiben (Dateiname aus Vorlage)
    D->>P: Skript starten mit SARAH_SCAN_DIR, SARAH_SCAN_FILENAME
    P->>P: convert PNG → PDF
    P->>N: PDF in den Consume-Ordner
    P->>F: PNG löschen
    N->>N: OCR, Ablage
```
[Diagramm in groß](diagrams/paperless-ablauf.svg)

Parallel dazu verschickt sarah die Ereignisse `button-pressed`, `scan-started` und `scan-completed` an die [[Web-UI]] und hält den letzten Scan für die Vorschau im Speicher (siehe [[API-Referenz#vorschau]]).

## Einrichtung

### 1. Consume-Ordner festlegen

Den Ordner, den paperless überwacht, als `SARAH_SCAN_DIR` eintragen. Läuft paperless per docker-compose, ist das der Host-Pfad des Volumes, das im Container auf `/usr/src/paperless/consume` liegt:

```yaml
# docker-compose.yml von paperless (Ausschnitt)
services:
  webserver:
    volumes:
      - ./consume:/usr/src/paperless/consume
```

```ini
# systemd/sarah.service (Ausschnitt)
Environment="SARAH_SCAN_DIR=/home/pi/paperless/consume"
Environment="SARAH_POST_SCAN_PROCESS=/home/pi/sarah/post-process.sh"
```

> **Hinweis:** sarah legt `SARAH_SCAN_DIR` beim Start an, falls es fehlt (`os.MkdirAll`, Rechte `0755`).

### 2. Post-Scan-Skript einrichten

sarah ruft das Skript nach jedem erfolgreich gespeicherten Scan auf, egal ob er über eine Taste, die Web-UI oder die REST-API ausgelöst wurde. Übergeben werden zusätzlich zur eigenen Umgebung:

| Variable | Inhalt |
| :--- | :--- |
| `SARAH_SCAN_DIR` | Verzeichnis des Scans (wie konfiguriert) |
| `SARAH_SCAN_FILENAME` | Dateiname der PNG, z. B. `scan_1_3_20261106_171050.png` |

Ausgabe und Exit-Code des Skripts landen im Log von sarah (`journalctl -u sarah`). Ein Fehler im Skript bricht den Scan nicht ab, die PNG bleibt dann liegen.

### Beispiel: PNG → PDF für paperless

Im Repository liegt `post-process.sh` nur als **auskommentierte Vorlage**: Wie nachbearbeitet wird, hängt ganz von der eigenen Umgebung ab, deshalb tut das Skript ohne Anpassung nichts. Für den Weg in paperless sieht ein passendes Skript so aus:

```bash
#!/bin/bash

LOGFILE=/tmp/post-process.log
CONSUME_FOLDER="/home/pi/paperless/consume"

echo "--- Environment ---" >> "$LOGFILE"
echo "SARAH_SCAN_DIR: $SARAH_SCAN_DIR" >> "$LOGFILE"
echo "SARAH_SCAN_FILENAME: $SARAH_SCAN_FILENAME" >> "$LOGFILE"
echo "CONSUME_FOLDER: $CONSUME_FOLDER" >> "$LOGFILE"
echo "---------------------" >> "$LOGFILE"

INPUT_FILE="$SARAH_SCAN_DIR/$SARAH_SCAN_FILENAME"

if [[ "$SARAH_SCAN_FILENAME" == *.png ]] || [[ "$SARAH_SCAN_FILENAME" == *.PNG ]]; then
    base_filename="${SARAH_SCAN_FILENAME%.*}"
    pdf_filepath="$CONSUME_FOLDER/${base_filename}.pdf"

    echo "INPUT_FILE: $INPUT_FILE" >> "$LOGFILE"
    convert "$INPUT_FILE" "$pdf_filepath" &>> "$LOGFILE"

    if [ $? -eq 0 ]; then
        echo "Erfolgreich konvertiert nach: $pdf_filepath" >> $LOGFILE
        rm -v "$INPUT_FILE" &>> "$LOGFILE"
    else
        echo "Fehler bei der Konvertierung von $INPUT_FILE" >> $LOGFILE
    fi
fi
```

Ablauf:

```mermaid
%% diagram: post-process-ablauf
flowchart TD
    start(["Aufruf durch sarah"]) --> log["Umgebung in<br>/tmp/post-process.log schreiben"]
    log --> png{"Endung .png<br>oder .PNG?"}
    png -->|nein| ende(["Ende, nichts zu tun"])
    png -->|ja| ziel["Ziel: CONSUME_FOLDER/name.pdf"]
    ziel --> convert["convert PNG → PDF"]
    convert --> ok{"Exit-Code 0?"}
    ok -->|ja| rm["PNG löschen"]
    ok -->|nein| fehler["Fehler ins Log,<br>PNG bleibt liegen"]
    rm --> ende2(["Ende"])
    fehler --> ende2
```
[Diagramm in groß](diagrams/post-process-ablauf.svg)

`CONSUME_FOLDER` an die eigene Umgebung anpassen. Das Skript als `post-process.sh` neben das Binary legen, ausführbar machen (`chmod +x`) und in `SARAH_POST_SCAN_PROCESS` eintragen.

**Warum die PNG gelöscht wird:** paperless verarbeitet auch PNG-Dateien. Liegt `SARAH_SCAN_DIR` im Consume-Ordner und bliebe die PNG neben dem PDF liegen, würde paperless jedes Dokument doppelt importieren. Deshalb löscht das Skript die PNG, sobald die Umwandlung geklappt hat.

> **Hinweis:** Weil die PNG kurz nach dem Scan verschwindet, liefert `/scans/:filename` meist 404. Die Web-UI zeigt die Vorschau deshalb aus dem Speicher von sarah (`/preview/last`).

### 3. Dateinamen steuern

Der Dateiname kommt aus der Vorlage im Feld `Filename` des Scans bzw. Watchers (Details in [[Watcher-und-Tasten#dateinamen]]). Das Skript bekommt ihn in `SARAH_SCAN_FILENAME` und kann daran z. B. unterschiedliche Ziele festmachen:

| Vorlage | Ergebnis |
| :--- | :--- |
| *(leer)* | `scan_7_20261106_171050.png` |
| `scan_{doc}_{index}_{date}_{time}` | `scan_3_1_20261106_171050.png` |

## Voraussetzungen auf dem Pi

| Was | Warum |
| :--- | :--- |
| ImageMagick (`convert`) | Umwandlung PNG → PDF im Skript |
| Schreibrechte des Dienst-Benutzers (`User=pi`) auf `SARAH_SCAN_DIR` und den Consume-Ordner | sarah schreibt die PNG, das Skript das PDF |
| paperless darf die Dateien lesen und löschen | Der Consumer entfernt verarbeitete Dateien aus dem Consume-Ordner. Bei Docker `USERMAP_UID`/`USERMAP_GID` passend zum Benutzer von sarah setzen |
| Gruppe `scanner` (`Group=scanner` in der Unit) | Zugriff auf den USB-Scanner |

> **Hinweis:** Bricht `convert` mit „attempt to perform an operation not allowed by the security policy `PDF`“ ab, verbietet die ImageMagick-Policy das Schreiben von PDFs. Dann in `/etc/ImageMagick-6/policy.xml` die Zeile für `pattern="PDF"` auf `rights="read|write"` setzen, oder im Skript `img2pdf` statt `convert` verwenden (verlustfrei, schneller).

## Fehlersuche

| Symptom | Prüfen |
| :--- | :--- |
| Taste löst nichts aus | Web-UI → Watcher: Hinweis „kein Watcher eingerichtet“? Dann Watcher für diese Taste anlegen. Log: `journalctl -u sarah -f` |
| PNG bleibt im Consume-Ordner liegen | `/tmp/post-process.log` und `journalctl -u sarah`: Fehler von `convert`? Skript ausführbar (`chmod +x`)? |
| paperless importiert doppelt (PNG und PDF) | Das Skript löscht die PNG nur nach erfolgreicher Umwandlung, siehe Zeile darüber |
| PDF kommt nicht in paperless an | Liegt es im Consume-Ordner? Rechte für den paperless-Container? Log des paperless-Consumers |
| Kein Post-Processing | `SARAH_POST_SCAN_PROCESS` gesetzt? Bei Tasten-Scans loggt sarah sonst „No post-scan process configured.“ |
