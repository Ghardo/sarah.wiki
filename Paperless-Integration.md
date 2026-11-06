# Paperless Integration

sarah is meant as a feeder for [paperless-ngx](https://docs.paperless-ngx.com): one press of a button on the scanner is enough and the document ends up in paperless as a PDF. sarah itself knows nothing about paperless. The connection is made by two things:

1. **`SARAH_SCAN_DIR` points to the consume folder** of paperless (or an intermediate folder).
2. **A post-scan script** (`SARAH_POST_SCAN_PROCESS`) converts sarah's PNG into a PDF and puts it where paperless picks it up.

## Data flow

```mermaid
%% diagram: paperless-data-flow
flowchart LR
    button(["Button on the scanner"]) --> watcher["sarah<br>watcher loop"]
    ui(["Web UI / REST<br>POST /scan"]) --> scan
    watcher --> scan["doScan()<br>SANE scan"]
    scan --> png["PNG in<br>SARAH_SCAN_DIR"]
    png --> script["post-process.sh<br>(SARAH_POST_SCAN_PROCESS)"]
    script -->|"convert PNG → PDF"| consume["PDF in the<br>consume folder"]
    consume --> paperless(["paperless-ngx<br>consumer"])
    script -->|"on success"| rm["delete PNG"]
```
[Large diagram](diagrams/paperless-data-flow.svg)

## Sequence of a button scan

```mermaid
%% diagram: paperless-sequence
sequenceDiagram
    participant S as Scanner
    participant W as sarah watcher loop
    participant D as doScan()
    participant F as SARAH_SCAN_DIR
    participant P as post-process.sh
    participant N as paperless-ngx

    W->>S: query sensor options (every 50 ms)
    S-->>W: button “file” pressed
    W->>W: watcher for device:file exists?
    W->>S: close watcher connection
    W->>D: executeWatchedScan() as goroutine
    D->>S: set options, ReadImage()
    S-->>D: image
    D->>F: write PNG (file name from template)
    D->>P: start script with SARAH_SCAN_DIR, SARAH_SCAN_FILENAME
    P->>P: convert PNG → PDF
    P->>N: PDF into the consume folder
    P->>F: delete PNG
    N->>N: OCR, filing
```
[Large diagram](diagrams/paperless-sequence.svg)

At the same time sarah sends the events `button-pressed`, `scan-started` and `scan-completed` to the [[Web-UI]] and keeps the last scan in memory for the preview (see [[API-Reference#preview]]).

## Setup

### 1. Choose the consume folder

Set the folder paperless watches as `SARAH_SCAN_DIR`. If paperless runs via docker-compose, this is the host path of the volume mounted at `/usr/src/paperless/consume` in the container:

```yaml
# docker-compose.yml of paperless (excerpt)
services:
  webserver:
    volumes:
      - ./consume:/usr/src/paperless/consume
```

```ini
# systemd/sarah.service (excerpt)
Environment="SARAH_SCAN_DIR=/home/pi/paperless/consume"
Environment="SARAH_POST_SCAN_PROCESS=/home/pi/sarah/post-process.sh"
```

> **Note:** sarah creates `SARAH_SCAN_DIR` at startup if it is missing (`os.MkdirAll`, permissions `0755`).

### 2. Set up the post-scan script

sarah calls the script after every successfully saved scan, whether it was triggered by a button, the web UI or the REST API. In addition to its own environment it passes:

| Variable | Contents |
| :--- | :--- |
| `SARAH_SCAN_DIR` | Directory of the scan (as configured) |
| `SARAH_SCAN_FILENAME` | File name of the PNG, e.g. `scan_1_3_20261106_171050.png` |

Output and exit code of the script end up in sarah's log (`journalctl -u sarah`). An error in the script does not abort the scan; the PNG then stays where it is.

### Example: PNG → PDF for paperless

The repository only contains `post-process.sh` as an **empty template**: how scans are post-processed depends entirely on your own setup, so the script does nothing until you adapt it. For paperless, a suitable script looks like this:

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
        echo "Converted successfully to: $pdf_filepath" >> $LOGFILE
        rm -v "$INPUT_FILE" &>> "$LOGFILE"
    else
        echo "Conversion of $INPUT_FILE failed" >> $LOGFILE
    fi
fi
```

Flow:

```mermaid
%% diagram: post-process-flow
flowchart TD
    start(["Called by sarah"]) --> log["Write environment to<br>/tmp/post-process.log"]
    log --> png{"Extension .png<br>or .PNG?"}
    png -->|no| done(["Done, nothing to do"])
    png -->|yes| target["Target: CONSUME_FOLDER/name.pdf"]
    target --> convert["convert PNG → PDF"]
    convert --> ok{"Exit code 0?"}
    ok -->|yes| rm["Delete PNG"]
    ok -->|no| error["Error to log,<br>PNG stays"]
    rm --> done2(["Done"])
    error --> done2
```
[Large diagram](diagrams/post-process-flow.svg)

Adjust `CONSUME_FOLDER` to your setup. Put the script next to the binary as `post-process.sh`, make it executable (`chmod +x`) and set it in `SARAH_POST_SCAN_PROCESS`.

**Why the PNG is deleted:** paperless also processes PNG files. If `SARAH_SCAN_DIR` is the consume folder and the PNG stayed next to the PDF, paperless would import every document twice. That is why the script deletes the PNG as soon as the conversion has succeeded.

> **Note:** Because the PNG disappears shortly after the scan, `/scans/:filename` usually returns 404. The web UI therefore shows the preview from sarah's memory (`/preview/last`).

### 3. Control the file names

The file name comes from the template in the `Filename` field of the scan or watcher (details in [[Watchers-and-Buttons#file-names]]). The script receives it in `SARAH_SCAN_FILENAME` and can use it, for example, to choose different targets:

| Template | Result |
| :--- | :--- |
| *(empty)* | `scan_7_20261106_171050.png` |
| `scan_{doc}_{index}_{date}_{time}` | `scan_3_1_20261106_171050.png` |

## Requirements on the Pi

| What | Why |
| :--- | :--- |
| ImageMagick (`convert`) | PNG → PDF conversion in the script |
| Write permissions of the service user (`User=pi`) on `SARAH_SCAN_DIR` and the consume folder | sarah writes the PNG, the script the PDF |
| paperless may read and delete the files | The consumer removes processed files from the consume folder. With Docker, set `USERMAP_UID`/`USERMAP_GID` to match sarah's user |
| Group `scanner` (`Group=scanner` in the unit) | Access to the USB scanner |

> **Note:** If `convert` fails with "attempt to perform an operation not allowed by the security policy `PDF`", the ImageMagick policy forbids writing PDFs. In that case set the line for `pattern="PDF"` in `/etc/ImageMagick-6/policy.xml` to `rights="read|write"`, or use `img2pdf` instead of `convert` in the script (lossless, faster).

## Troubleshooting

| Symptom | Check |
| :--- | :--- |
| Button does nothing | Web UI → Watchers: message "no watcher is set up for it"? Then create a watcher for this button. Log: `journalctl -u sarah -f` |
| PNG stays in the consume folder | `/tmp/post-process.log` and `journalctl -u sarah`: error from `convert`? Script executable (`chmod +x`)? |
| paperless imports twice (PNG and PDF) | The script deletes the PNG only after a successful conversion, see the row above |
| PDF does not arrive in paperless | Is it in the consume folder? Permissions for the paperless container? Log of the paperless consumer |
| No post-processing | Is `SARAH_POST_SCAN_PROCESS` set? Otherwise sarah logs "No post-scan process configured." for button scans |
