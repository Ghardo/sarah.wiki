# Post-Processes

After every saved scan sarah can start a **post-process**: any executable file, e.g. a shell, Ruby or Python script with a shebang, or a binary. The typical use is converting the scan into a PDF for paperless (see [[Paperless-Integration]]), but anything else works too, e.g. OCR, merging pages or uploading.

There can be any number of post-processes. Every scan and every watcher picks **exactly one** (or none), one of them is the **default**. Since 2.9.0, replaces `SARAH_POST_SCAN_PROCESS` (see [[Post-Processes#migrating-from-sarah_post_scan_process]]).

Source: `src/postprocess.go`, in the web UI the **Post-process** tab (`PostProcessView.vue`).

## Directory and manifest.json

All files live in `SARAH_POST_PROCESS_DIR` (default `post-process`, relative to the working directory, so `/home/pi/sarah/post-process` for the systemd service). sarah creates the directory at startup. The metadata is stored in `manifest.json` in the same directory:

```json
{
  "processes": [
    {
      "id": "pdf",
      "name": "PDF",
      "description": "Converts every scan into a PDF and deletes the image afterwards.",
      "default": true,
      "file": "to-pdf.sh"
    }
  ]
}
```

| Field | Type | Meaning |
| :--- | :--- | :--- |
| `id` | string | Unique ID. Entries created in the web UI get 8 hex characters, hand-written ones may be descriptive (`pdf`, `ocr`) |
| `name` | string | Display name, required |
| `description` | string | Description, shown in the selection of scan and watcher |
| `default` | bool | At most one entry is the default. Setting it on one entry removes it from all others |
| `file` | string | File name in the directory. Empty as long as nothing has been uploaded |

```
post-process/
├── manifest.json
├── to-pdf.sh          # file of the entry "pdf"
└── ocr.env            # helper files may live next to it
```

The repository ships `post-process/manifest.json` with one entry "Example" (default) and `post-process/post-process.sh`, which does nothing. Replace the file with your own script or add more entries.

sarah reads the manifest again for every scan, so entries changed by hand apply immediately, without a restart. If the manifest is invalid, sarah keeps running, just without post-process (error in the log).

> **Note:** File names on upload: no path, not starting with `.`, not `manifest.json`. Two entries must not use the same file (`409`).

## Selection for scan and watcher

In the [[API-Reference#scanrequest]] the selection is the field `PostProcess`:

| Value | Effect |
| :--- | :--- |
| *(empty / missing)* | The default process, if one is marked, otherwise none |
| `none` | No post-process |
| `<id>` | This process. If it does not exist (anymore), none runs (warning in the log) |

Watchers from older versions have no `PostProcess` and therefore get the default. The web UI shows the selection in the **File** section of the scan form and the watcher editor, the default is preselected. If a selected process is deleted, the selection there falls back to the default.

```mermaid
%% diagram: post-process-selection
flowchart TD
    start(["Scan saved"]) --> sel{"PostProcess?"}
    sel -->|"none"| nothing(["no post-process"])
    sel -->|"empty"| def{"Entry with<br>default: true?"}
    def -->|no| nothing
    def -->|yes| run
    sel -->|"ID"| exists{"ID in the manifest?"}
    exists -->|no| warn["WARN in the log"] --> nothing
    exists -->|yes| run
    run{"File uploaded?"} -->|no| fail["post-process-finished<br>with error"]
    run -->|yes| start2(["runPostProcess()"])
```
[Large diagram](diagrams/post-process-selection.svg)

## Execution

```mermaid
%% diagram: post-process-execution
sequenceDiagram
    participant S as Scan (button or POST /scan)
    participant R as runPostProcess()
    participant M as manifest.json
    participant P as post-process file
    participant E as /events

    S->>R: selection and postProcessJob
    R->>M: resolvePostProcess(selection)
    M-->>R: entry
    R->>R: lock postProcessRunMutex (one after another)
    R->>R: file not executable? chmod +x
    R->>P: start without arguments, working directory SARAH_POST_PROCESS_DIR
    P-->>R: exit code, stdout and stderr
    R->>R: output to sarah's log
    R->>E: post-process-finished
```
[Large diagram](diagrams/post-process-execution.svg)

- **Started directly:** sarah executes the file without a shell and without arguments. The kernel evaluates the shebang (`#!/bin/bash`, `#!/usr/bin/env ruby`).
- **Working directory** is `SARAH_POST_PROCESS_DIR`. Relative paths in the script refer to it, so helper files can live next to the script.
- **One after another:** post-processes never run in parallel (`postProcessRunMutex`), even if several scans arrive in quick succession. Scripts merging pages don't get in each other's way. The next scan does not wait for it, only the next post-process.
- **Executable:** uploads get `0755`. If the execute permission is missing (e.g. after `scp` or `git`), sarah sets it before starting.
- **Result:** an exit code ≠ 0 counts as failure. Output and result go to the log (`journalctl -u sarah`), and the event `post-process-finished` is sent (last 4000 characters of the output). The web UI shows a notification on failure. The scan itself still counts as successful.
- For button scans and for `POST /scan` the post-process runs in the background after saving. The response of `/scan` does not wait for it.

## Environment variables

The process inherits sarah's complete environment, so variables from the systemd unit (e.g. `PDF_TARGET_DIR`) are passed on as well. In addition sarah sets:

| Variable | Contents |
| :--- | :--- |
| `SARAH_SCAN_DIR` | Scan directory (absolute) |
| `SARAH_SCAN_FILENAME` | File name of the scan, e.g. `scan_3_1_20261112_101500.png` |
| `SARAH_SCAN_PATH` | Full path of the scan |
| `SARAH_SCAN_FORMAT` | `png` or `jpeg` |
| `SARAH_SCAN_SOURCE` | `api` (web UI/REST) or `button` (watcher) |
| `SARAH_SCAN_DEVICE` | SANE device, e.g. `backend:libusb:001:002` |
| `SARAH_SCAN_SENSOR` | Button of the watcher, empty for `api` |
| `SARAH_SCAN_DOC` | Document counter `{doc}` (see [[Watchers-and-Buttons#file-names]]) |
| `SARAH_SCAN_INDEX` | Page counter `{index}` within the document |
| `SARAH_SCAN_NEW_DOC` | `1` if this scan started a new document, otherwise `0` |
| `SARAH_POST_PROCESS_ID` | ID of the process |
| `SARAH_POST_PROCESS_NAME` | Name of the process |
| `SARAH_POST_PROCESS_DIR` | Post-process directory (absolute) |
| `SARAH_VERSION` | sarah version |

`SARAH_SCAN_DOC`, `SARAH_SCAN_INDEX` and `SARAH_SCAN_NEW_DOC` help with merging: all pages with the same `SARAH_SCAN_DOC` belong to one document, regardless of the file name template.

## Dependencies and PATH

Dependencies (img2pdf, ocrmypdf, Docker, Ruby gems …) have to be checked or bundled by the file itself. sarah installs nothing.

`PATH` is the one of the service. Under systemd that is only `/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin`, `.bashrc` and profiles are not read. Interpreters installed with mise, rbenv, pyenv etc. are therefore not found by `#!/usr/bin/env ruby`. Use an absolute path in the shebang instead (`env -S` from GNU coreutils ≥ 8.30):

```ruby
#!/usr/bin/env -S /home/pi/.local/bin/mise exec ruby@3 -- ruby
puts "Scan: #{ENV['SARAH_SCAN_PATH']}"
```

mise picks the matching Ruby version itself. The same applies to tools the script calls: from `~/.local/bin` (pipx) or mise always with an absolute path.

## Managing

### Web UI

Tab **Post-process** (`#postprocess`):

| Element | Function |
| :--- | :--- |
| List | Name, default marker, description, file with size and modification time. Hint for a missing file ("no file", "file missing") |
| **New post-process** / **Edit** | Name, description, default |
| **Download** | Download the current file |
| **Upload …** | Choose a file. Replaces the existing one (after confirmation). For a new entry the file is uploaded on save |
| **Delete** | Remove the entry including its file |
| Explanation at the bottom | Environment variables, working directory, exit code, PATH hint |

Changes from another tab or via the API reach all open web UIs immediately through the event `post-processes-changed`.

### REST

| Method | Path | Description |
| :--- | :--- | :--- |
| GET | `/post-process` | List including `dir` |
| POST | `/post-process` | Create |
| PUT / DELETE | `/post-process/:id` | Update / delete including the file |
| GET / PUT | `/post-process/:id/file` | Download / upload the file |

Details: [[API-Reference#post-processes]].

### By hand

Putting the file into the directory and adding it to `manifest.json` is enough, no restart needed. The web UI shows new entries after **Refresh**.

## Migrating from SARAH_POST_SCAN_PROCESS

Up to 2.8.0 there was exactly one script via `SARAH_POST_SCAN_PROCESS`. Since 2.9.0 the variable is no longer evaluated. If it is still set, sarah logs `Note: SARAH_POST_SCAN_PROCESS is no longer used, …` at startup. To migrate:

```bash
cd /home/pi/sarah
mkdir -p post-process
cp post-process.sh post-process/to-pdf.sh   # plus helper files if any
cat > post-process/manifest.json <<'EOF'
{ "processes": [ { "id": "pdf", "name": "PDF", "default": true, "file": "to-pdf.sh" } ] }
EOF
```

Then replace `SARAH_POST_SCAN_PROCESS` in the unit with `SARAH_POST_PROCESS_DIR` (or remove the line, the default matches `WorkingDirectory`). Existing watchers have no `PostProcess`, so they automatically use the default and behave as before.

> **Note:** Scripts that look for files relative to their own location (e.g. `$(dirname "$0")/ocr.env`) need those files in `post-process/` as well after the move.

## Log messages

| Message | Meaning |
| :--- | :--- |
| `Post-processes: 2 configured in /home/pi/sarah/post-process` | At startup: directory and count |
| `Running post-process 'PDF' (…) for scan_….png` | Start |
| `Post-process 'PDF' finished successfully. Output: …` | Exit 0 |
| `ERROR: post-process 'PDF' failed: exit status 1. Output: …` | Exit ≠ 0 or file could not be started |
| `… failed: fork/exec …: no such file or directory` | Interpreter from the shebang not found, see "Dependencies and PATH" above |
| `WARN: post-process '…' does not exist (anymore), skipping` | Selected ID no longer exists |
| `WARN: post-process '…' has no file, skipping` | Entry without a file |
| `ERROR: could not load post-processes: invalid manifest.json: …` | Broken manifest, no post-processes |
