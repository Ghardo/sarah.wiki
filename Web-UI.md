# Web UI

The web UI is available at `http://<host>:7575/ui/`. A browser requesting `/` is redirected there. API clients still get the text "Hi, i am sarah. Version: …" at `/` (distinguished by the `Accept` header).

The UI is built with Vue 3, Vite and TypeScript (`web/`), without a UI library, and is embedded into the binary via `go:embed` (about 40 KB gzip). It follows the system's light/dark mode and also works on phones.

## Sections

| Section | Contents |
| :--- | :--- |
| **Scan** | Form built from the device options (`/config`), size presets A4/A5/A6/Letter/Maximum, area selection via "Preview", file name template, `NewDoc`, file format PNG/JPEG with quality, post-process. After the scan: preview, size, trigger and download |
| **Watchers** | List with status (active, scanning, new document) file format (`PNG`, `JPEG 80`) and post-process (`→ PDF`), options as chips. Editor for creating and editing |
| **Post-process** | Create, edit and delete post-processes, set the default, download and upload the file. At the bottom an explanation of the environment variables. See [[Post-Processes#web-ui]] |
| **Devices** | Found scanners and all options as a table (group, type, values, notes such as "read-only", "advanced") |

The section is kept in the URL hash (`#scan`, `#watchers`, `#postprocess`, `#devices`), so bookmarks and reloads work.

## Scanner selection

Searching for scanners (`GET /list`) can take a few seconds. So the browser remembers the selected scanner with vendor and model (`localStorage`, `sarah:device` and `sarah:deviceInfo`) and shows it right away on the next visit. Its options load at once. The device list is fetched again in the background:

- If the remembered scanner is still there, nothing changes.
- If it is gone, the notice "Scanner … is no longer found." appears and the first found scanner is selected.
- Scanning is only possible with a known scanner. If the browser only has a bare name from older versions (without vendor and model), the UI loads the options once the search has confirmed the scanner.

> **Note:** Since version 2.11.1. While the search runs it holds `saneDeviceMutex`; a scan started meanwhile waits until it is done.

## Scan form

- Shown are active, settable options with a single value (no arrays such as gamma tables, no sensors, no action buttons). Advanced options can be shown on demand.
- **Empty field = device default.** Only options that are set are sent. The reason: `/config` only returns the description of the options, not their current values.
- Defaults for a new scan or watcher: `mode=Color`, `resolution=300`, area A4, as far as the device supports it.
- The browser remembers the settings per device (`localStorage`).
- The size presets set `tl-x`, `tl-y`, `br-x`, `br-y` (in mm) and are limited to the maximum area of the device.

## File format

In the **File** section of the scan form and the watcher editor (`FormatFields.vue`):

- **File format:** PNG (lossless) or JPEG (compressed).
- **JPEG quality:** slider and number field 1–100, only visible for JPEG. Lower = smaller file.
- sarah appends the extension `.png` or `.jpg` to the file name template to match.
- **Post-process** (`PostProcessField.vue`): one of the configured post-processes or "None", the default is preselected, its description below. Without configured post-processes the field is hidden. If a saved process has been deleted, the selection falls back to the default.

The UI fetches the defaults for new scans and watchers (JPEG quality, placeholder of the file name template) from `GET /defaults` before the first render (`defaults.ts`). They can therefore be changed via `SARAH_JPEG_QUALITY` and `SARAH_FILENAME_TEMPLATE` without rebuilding the UI. If sarah is older or not reachable, the built-in values apply (85, `scan_{index}_{date}_{time}`). See [[Configuration#fine-tuning]].

## Scan area

If the device describes its area in mm (`tl-x`, `tl-y`, `br-x`, `br-y` with unit mm and a range), a **Preview** button sits next to the size presets. The area selection is hidden by default. The button shows it below the size presets (`AreaSelect.vue`) and scans a preview right away the first time. A second click hides it again, so does switching the device.

- The preview fetches an image of the whole bed at about `SARAH_PREVIEW_RESOLUTION` (default 75 dpi) via [[API-Reference#post-preview]]. **Rescan preview** fetches a new one. The image stays in the browser only (object URL) and is dropped when the device changes. Without a preview the bed is shown empty, selecting still works.
- **Draw a rectangle:** click on a free spot and drag.
- **Adjust:** all four corners have a handle. Dragging a corner past the opposite one flips the rectangle.
- **Move:** grab inside the rectangle and drag.
- **Edges:** the rectangle always stays on the bed. Corners are clamped to the bed, and moving is limited so the whole rectangle stays inside. Stored values outside the bed (e.g. from another device) are clamped when shown.
- Areas narrower or lower than 5 mm are discarded on release and the previous area stays (protection against accidental clicks).
- The values go straight into `tl-x` … `br-y` (rounded to 0.1 mm). The form fields and size presets follow. A custom area matches no preset, so none is highlighted then. **Whole area** selects everything.
- If a feeder is selected as `source` (value contains `ADF`, `Feeder`, `Duplex` or `Einzug`), no preview is scanned and the button in the area is disabled.
- On touch devices the handles are larger, and dragging does not scroll the page (`touch-action: none`).

```mermaid
%% diagram: preview-sequence
sequenceDiagram
    participant U as User
    participant V as ScanView / AreaSelect
    participant P as POST /preview
    participant D as scanDevice()

    U->>V: Preview (next to the size presets)
    V->>V: show area selection
    V->>P: Device, options from the form
    P->>P: beginScan(source=preview) → scan-started
    P->>D: previewOptions(): whole bed, SARAH_PREVIEW_RESOLUTION, preview=true
    D-->>P: PNG
    P->>P: done() → scan-completed without a file
    P-->>V: image/png
    V->>V: show image below the rectangle
    U->>V: drag rectangle, adjust corners
    V->>V: set tl-x, tl-y, br-x, br-y (clamped to the bed)
    U->>V: Scan
    V->>V: POST /scan with the selected area
```
[Large diagram](diagrams/preview-sequence.svg)

Converting pixels to mm is simple because the preview always shows the whole bed: `mm = min + px / width × (max − min)`, the same for y. The view has the aspect ratio of the bed and the image is stretched onto it.

## Live display

The UI keeps a connection to `/events` (Server-Sent Events, see [[API-Reference#events-sse]]). A dot in the top right shows "live" or "offline".

| Event | Display |
| :--- | :--- |
| Button without watcher pressed | Message "… no watcher is set up for it". In an open watcher editor the button is selected |
| Button with watcher pressed | Message "starting scan …", the scan button shows "Scan via button … in progress", the watcher entry shows "scanning" |
| Scan finished | Preview on the scan page, also for scans via the buttons |
| Scan failed | Error message |
| Watchers changed (e.g. in another tab) | List reloads |
| Post-process changed | List and selection fields reload |
| Post-process failed | Notification with name, file and error |

The preview comes from `/preview/last` because the post-process usually deletes the image right away (see [[Paperless-Integration]]).

## Disabling

```ini
Environment="SARAH_UI_ENABLED=false"
```

Then there is neither `/ui/` nor `/i18n`, and `/` always returns the text. The REST API and `/events` stay unchanged.

## Languages

English is the default, German is built in, and more languages can be added without rebuilding: [[Languages]].

## Source layout

| File | Contents |
| :--- | :--- |
| `web/src/App.vue` | Header, sections, loading devices and options, messages |
| `web/src/components/ScanView.vue` | Scan form, preview scan, result |
| `web/src/components/AreaSelect.vue` | Scan area: rectangle with corner handles, moving, clamping to the bed |
| `web/src/components/WatchersView.vue` | Watcher list and editor |
| `web/src/components/FormatFields.vue` | File format and JPEG quality (scan and watcher) |
| `web/src/components/PostProcessView.vue` | Post-process tab: list, editor, download/upload, explanation |
| `web/src/components/PostProcessField.vue` | Selection of the post-process (scan and watcher) |
| `web/src/components/DevicesView.vue` | Devices, option table |
| `web/src/components/OptionsForm.vue`, `OptionField.vue` | Form built from SANE options |
| `web/src/api.ts` | REST calls, option cache |
| `web/src/events.ts` | SSE client, live state |
| `web/src/postprocess.ts` | List of post-processes (shared, reloaded on `post-processes-changed`), default, valid selection |
| `web/src/defaults.ts` | Defaults from `GET /defaults` |
| `web/src/i18n.ts` | Loading languages, `t()` |
| `web/src/options.ts` | Filters, units, paper sizes, scan bed (`scanBed`), defaults |
