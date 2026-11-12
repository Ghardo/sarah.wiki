# Paperless Integration

sarah is meant as a feeder for [paperless-ngx](https://docs.paperless-ngx.com): one press of a button on the scanner is enough and the document ends up in paperless as a PDF. sarah itself knows nothing about paperless. The connection is made by two things:

1. **A post-process** (example below) converts sarah's image (PNG or JPEG) into a PDF and puts it where paperless picks it up. Post-processes in general: [[Post-Processes]].
2. **The script's target folder** is the consume folder of paperless.

## Data flow

```mermaid
%% diagram: paperless-data-flow
flowchart LR
    button(["Button on the scanner"]) --> watcher["sarah<br>watcher loop"]
    ui(["Web UI / REST<br>POST /scan"]) --> scan
    watcher --> scan["doScan()<br>SANE scan"]
    scan --> img["PNG or JPEG with dpi<br>in SARAH_SCAN_DIR"]
    img --> script["post-process PDF<br>post-process/to-pdf.sh"]
    script -->|"img2pdf or ImageMagick"| consume["PDF in<br>PDF_TARGET_DIR"]
    consume --> paperless(["paperless-ngx<br>consumer"])
    script -->|"on success"| rm["delete image"]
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
    participant P as to-pdf.sh
    participant N as paperless-ngx

    W->>S: query sensor options (every SARAH_POLL_INTERVAL)
    S-->>W: button “file” pressed
    W->>W: watcher for device:file exists?
    W->>S: close watcher connection
    W->>D: executeWatchedScan() as goroutine
    D->>S: set options, read resolution, ReadImage()
    S-->>D: image
    D->>F: write PNG or JPEG with dpi (file name from template)
    D->>P: start script with SARAH_SCAN_DIR, SARAH_SCAN_FILENAME
    P->>P: img2pdf or ImageMagick → .name.pdf.part
    P->>N: rename to name.pdf in the consume folder
    P->>F: delete image
    N->>N: OCR, filing
```
[Large diagram](diagrams/paperless-sequence.svg)

At the same time sarah sends the events `button-pressed`, `scan-started` and `scan-completed` to the [[Web-UI]] and keeps the last scan in memory for the preview (see [[API-Reference#get-previewlast]]).

## Setup

### 1. Choose the folders

**Two separate folders** are recommended: sarah writes the images into a folder of its own, the script only puts the finished PDF into the consume folder. paperless then never sees an image or a half-written file.

```ini
# systemd/sarah.service (excerpt)
Environment="SARAH_SCAN_DIR=/home/pi/sarah/scans"
Environment="SARAH_POST_PROCESS_DIR=/home/pi/sarah/post-process"
Environment="PDF_TARGET_DIR=/home/pi/paperless/consume"
```

If paperless runs via docker-compose, the consume folder is the host path of the volume mounted at `/usr/src/paperless/consume` in the container:

```yaml
# docker-compose.yml of paperless (excerpt)
services:
  webserver:
    volumes:
      - ./consume:/usr/src/paperless/consume
```

> **Note:** sarah creates `SARAH_SCAN_DIR` at startup if it is missing (`os.MkdirAll`, permissions from `SARAH_DIR_MODE`, default `0755`).

### 2. Choose the file format

PNG or JPEG can be chosen per scan or watcher (web UI: section "File", REST: `Format`, `Quality`, see [[API-Reference#scanrequest]]):

| Format | Size A4, colour, 300 dpi (rough guide) | When |
| :--- | :--- | :--- |
| PNG | 10–25 MB | lossless, e.g. for photos or archive originals |
| JPEG, quality 85 | about 0.5–1.5 MB | normal documents, much smaller PDFs |

sarah saves grayscale and lineart scans as single-channel JPEG, which roughly halves the file again. In both formats sarah writes the **resolution** actually used (PNG `pHYs`, JPEG JFIF). img2pdf and ImageMagick compute the right page size from it: an A4 scan becomes an A4 PDF, not an 87 × 124 cm page as would happen without a dpi value (72 dpi assumed).

### 3. Set up the PDF post-process

sarah calls the selected post-process after every successfully saved scan, whether it was triggered by a button, the web UI or the REST API. The script below only needs `SARAH_SCAN_DIR` and `SARAH_SCAN_FILENAME`, all variables passed are listed in [[Post-Processes#environment-variables]].

Output and exit code of the script end up in sarah's log (`journalctl -u sarah`). An error in the script does not abort the scan, sarah reports it as `ERROR: post-process 'PDF' failed` and the web UI shows a notification.

### Example: image → PDF for paperless

The repository only ships `post-process/post-process.sh` as an **empty example** (entry "Example"): how scans are post-processed depends entirely on your own setup. For paperless, a suitable script looks like this:

```bash
#!/bin/bash
# Post-process for sarah (see the wiki page "Post-Processes").
#
# Converts every scan (PNG or JPEG) into a PDF in the target folder and then
# deletes the image. sarah passes SARAH_SCAN_DIR and SARAH_SCAN_FILENAME.
#
# Configurable via the environment (e.g. in the systemd unit):
#   PDF_TARGET_DIR  target folder of the PDFs (default: scan directory)
#                   e.g. /home/pi/paperless/consume for paperless
#   KEEP_IMAGE      1 = keep the image after the conversion (default: 0)
#   LOGFILE         log file (default: /tmp/post-process.log)
#
# Prefers img2pdf for the conversion: it embeds PNG/JPEG unchanged (no
# re-encoding). Without img2pdf, ImageMagick is used. In both cases the page
# size follows from the dpi value sarah writes into the image.

set -uo pipefail

LOGFILE="${LOGFILE:-/tmp/post-process.log}"
TARGET_DIR="${PDF_TARGET_DIR:-${SARAH_SCAN_DIR:-}}"
KEEP_IMAGE="${KEEP_IMAGE:-0}"

# Messages go to the log file and to stdout (sarah adds the output to its log).
log() {
    echo "$(date '+%F %T') [${SARAH_SCAN_FILENAME:-?}] $*" | tee -a "$LOGFILE"
}

fail() {
    log "ERROR: $*"
    exit 1
}

: "${SARAH_SCAN_DIR:?SARAH_SCAN_DIR missing}"
: "${SARAH_SCAN_FILENAME:?SARAH_SCAN_FILENAME missing}"

input="$SARAH_SCAN_DIR/$SARAH_SCAN_FILENAME"

case "${SARAH_SCAN_FILENAME,,}" in
    *.png | *.jpg | *.jpeg) ;;
    *)
        log "not a PNG/JPEG, skipped"
        exit 0
        ;;
esac

[ -f "$input" ] || fail "file not found: $input"
mkdir -p "$TARGET_DIR" || fail "cannot create target folder: $TARGET_DIR"

base="${SARAH_SCAN_FILENAME%.*}"
pdf="$TARGET_DIR/$base.pdf"
# Temporary name without .pdf extension, so paperless/miniserve never see a half-written file
tmp="$TARGET_DIR/.$base.pdf.part"
trap 'rm -f "$tmp"' EXIT

if command -v img2pdf >/dev/null 2>&1; then
    tool=img2pdf
    out=$(img2pdf "$input" -o "$tmp" 2>&1)
elif command -v magick >/dev/null 2>&1; then
    tool=magick
    out=$(magick "$input" "pdf:$tmp" 2>&1)
elif command -v convert >/dev/null 2>&1; then
    tool=convert
    out=$(convert "$input" "pdf:$tmp" 2>&1)
else
    fail "neither img2pdf nor ImageMagick is installed"
fi
status=$?
[ -n "$out" ] && log "$tool: $out"
[ $status -eq 0 ] && [ -s "$tmp" ] || fail "conversion with $tool failed (exit $status)"

mv -f "$tmp" "$pdf" || fail "could not move the PDF to $pdf"
log "PDF created with $tool: $pdf"

if [ "$KEEP_IMAGE" != "1" ]; then
    rm -f "$input" && log "image deleted: $input"
fi
```

Flow:

```mermaid
%% diagram: post-process-flow
flowchart TD
    start(["Called by sarah"]) --> type{"Extension .png, .jpg<br>or .jpeg?"}
    type -->|no| skip(["Exit 0, skipped"])
    type -->|yes| exists{"File exists?"}
    exists -->|no| error
    exists -->|yes| tool{"img2pdf<br>installed?"}
    tool -->|yes| img2pdf["img2pdf → .name.pdf.part<br>(image embedded unchanged)"]
    tool -->|no| magick["magick or convert<br>→ .name.pdf.part"]
    img2pdf --> ok{"Exit 0 and<br>file not empty?"}
    magick --> ok
    ok -->|no| error["Error to log, exit 1<br>image stays, .part is removed"]
    ok -->|yes| mv["rename to<br>PDF_TARGET_DIR/name.pdf"]
    mv --> keep{"KEEP_IMAGE=1?"}
    keep -->|no| rm["Delete image"]
    keep -->|yes| finished(["Exit 0"])
    rm --> finished
```
[Large diagram](diagrams/post-process-flow.svg)

Save the script as `to-pdf.sh`. In the web UI under **Post-process** create an entry "PDF", mark it as default and upload the script (sarah makes it executable). Or by hand: put it into `post-process/` and add it to `manifest.json` (see [[Post-Processes#directory-and-manifestjson]]). New scans and watchers select the default automatically, as do existing watchers without a selection. The script is configured through the environment, e.g. in the systemd unit (the post-process inherits sarah's environment):

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `PDF_TARGET_DIR` | `SARAH_SCAN_DIR` | Target folder of the PDFs, for paperless the consume folder. Created if needed |
| `KEEP_IMAGE` | `0` | `1` = keep the image after the conversion |
| `LOGFILE` | `/tmp/post-process.log` | Log file. Every line also goes to stdout, i.e. into `journalctl -u sarah` |

Details:

- **No half-written files:** the PDF is created as `.name.pdf.part` (hidden, without `.pdf` extension) and only renamed when finished. paperless and file servers only ever see complete PDFs.
- **img2pdf before ImageMagick:** img2pdf embeds PNG and JPEG unchanged (no re-encoding, fast). ImageMagick encodes the image again. The script uses whatever is installed.
- **Why the image is deleted:** paperless also processes PNG and JPEG files. If the image were in the consume folder next to the PDF, paperless would import every document twice. With separate folders (see above) deleting is just cleaning up.

> **Note:** Because the image disappears shortly after the scan, `/scans/:filename` usually returns 404. The web UI therefore shows the preview from sarah's memory (`/preview/last`).

### 4. Control the file names

The file name comes from the template in the `Filename` field of the scan or watcher (details in [[Watchers-and-Buttons#file-names]]), the extension from the format. The script receives it in `SARAH_SCAN_FILENAME`, the PDF gets the same name with `.pdf`:

| Template | Format | Result |
| :--- | :--- | :--- |
| *(empty)* | PNG | `scan_7_20261106_171050.png` → `scan_7_20261106_171050.pdf` |
| `scan_{doc}_{index}_{date}_{time}` | JPEG | `scan_3_1_20261106_171050.jpg` → `scan_3_1_20261106_171050.pdf` |

## Requirements on the Pi

| What | Why |
| :--- | :--- |
| `img2pdf` (recommended, `sudo apt install img2pdf`) or ImageMagick (`magick`/`convert`) | Image → PDF conversion in the script. The script checks its dependencies itself |
| Write permissions of the service user (`User=pi`) on `SARAH_SCAN_DIR` and `PDF_TARGET_DIR` | sarah writes the image, the script the PDF |
| paperless may read and delete the files | The consumer removes processed files from the consume folder. With Docker, set `USERMAP_UID`/`USERMAP_GID` to match sarah's user |
| Group `scanner` (`Group=scanner` in the unit) | Access to the USB scanner |

> **Note:** img2pdf from the package sources lives in `/usr/bin` and is found by the systemd service. With `pipx install img2pdf` it is in `~/.local/bin`, which is not in the service's `PATH`.

> **Note:** If ImageMagick fails with "attempt to perform an operation not allowed by the security policy `PDF`", the policy forbids writing PDFs. Then install `img2pdf`, or set the line for `pattern="PDF"` in `/etc/ImageMagick-6/policy.xml` to `rights="read|write"`.

## Troubleshooting

| Symptom | Check |
| :--- | :--- |
| Button does nothing | Web UI → Watchers: message "no watcher is set up for it"? Then create a watcher for this button. Log: `journalctl -u sarah -f` |
| Image stays in `SARAH_SCAN_DIR` | `/tmp/post-process.log` or `journalctl -u sarah`: conversion error? Script executable (`chmod +x`)? `KEEP_IMAGE=1` set? |
| "neither img2pdf nor ImageMagick is installed" | `sudo apt install img2pdf` |
| PDF page huge or tiny | Image scanned with an older sarah version (before 2.7.0, without dpi)? `identify -format '%x x %y %U' <image>` shows the stored resolution |
| paperless imports twice (image and PDF) | `SARAH_SCAN_DIR` points to the consume folder. Use separate folders (see setup) |
| PDF does not arrive in paperless | Is it in `PDF_TARGET_DIR`? Permissions for the paperless container (maybe `SARAH_FILE_MODE`)? Log of the paperless consumer |
| No post-processing | Web UI → **Post-process**: entry with a file present and marked as default (or selected in the watcher)? Is "None" selected for the scan/watcher? Log: `Post-processes: 0 configured` or `WARN: post-process … does not exist` |
| Script worked up to 2.8.0, not anymore | `SARAH_POST_SCAN_PROCESS` is ignored since 2.9.0, see [[Post-Processes#migrating-from-sarah_post_scan_process]] |
