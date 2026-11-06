# Web UI

The web UI is available at `http://<host>:7575/ui/`. A browser requesting `/` is redirected there. API clients still get the text "Hi, i am sarah. Version: …" at `/` (distinguished by the `Accept` header).

The UI is built with Vue 3, Vite and TypeScript (`web/`), without a UI library, and is embedded into the binary via `go:embed` (about 40 KB gzip). It follows the system's light/dark mode and also works on phones.

## Sections

| Section | Contents |
| :--- | :--- |
| **Scan** | Form built from the device options (`/config`), size presets A4/A5/A6/Letter/Maximum, file name template, `NewDoc`. After the scan: preview, size, trigger and download |
| **Watchers** | List with status (active, scanning, new document), options as chips. Editor for creating and editing |
| **Devices** | Found scanners and all options as a table (group, type, values, notes such as "read-only", "advanced") |

The section is kept in the URL hash (`#scan`, `#watchers`, `#devices`), so bookmarks and reloads work.

## Scan form

- Shown are active, settable options with a single value (no arrays such as gamma tables, no sensors, no action buttons). Advanced options can be shown on demand.
- **Empty field = device default.** Only options that are set are sent. The reason: `/config` only returns the description of the options, not their current values.
- Defaults for a new scan or watcher: `mode=Color`, `resolution=300`, area A4, as far as the device supports it.
- The browser remembers the settings per device (`localStorage`).
- The size presets set `tl-x`, `tl-y`, `br-x`, `br-y` (in mm) and are limited to the maximum area of the device.

## Live display

The UI keeps a connection to `/events` (Server-Sent Events, see [[API-Reference#events-sse]]). A dot in the top right shows "live" or "offline".

| Event | Display |
| :--- | :--- |
| Button without watcher pressed | Message "… no watcher is set up for it". In an open watcher editor the button is selected |
| Button with watcher pressed | Message "starting scan …", the scan button shows "Scan via button … in progress", the watcher entry shows "scanning" |
| Scan finished | Preview on the scan page, also for scans via the buttons |
| Scan failed | Error message |
| Watchers changed (e.g. in another tab) | List reloads |

The preview comes from `/preview/last` because the post-scan script usually deletes the PNG right away (see [[Paperless-Integration]]).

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
| `web/src/components/ScanView.vue` | Scan form, result |
| `web/src/components/WatchersView.vue` | Watcher list and editor |
| `web/src/components/DevicesView.vue` | Devices, option table |
| `web/src/components/OptionsForm.vue`, `OptionField.vue` | Form built from SANE options |
| `web/src/api.ts` | REST calls, option cache |
| `web/src/events.ts` | SSE client, live state |
| `web/src/i18n.ts` | Loading languages, `t()` |
| `web/src/options.ts` | Filters, units, paper sizes, defaults |
