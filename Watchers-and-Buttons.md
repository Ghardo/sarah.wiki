# Watchers and Buttons

A **watcher** links a button on the scanner to a scan job. It consists of device, button (`WatchSensor`), options, file name template, `NewDoc`, file format and post-process (see [[Post-Processes]]), and is stored in `watchers.json` (see [[Configuration#watchersjson]]).

## How buttons are detected

The buttons of a USB scanner are usually **not an input device**: the scanner only exposes a vendor-specific USB interface, without an HID part like a keyboard. The kernel creates no `/dev/input/event*` and a button press triggers no event. The button state can only be queried through the SANE driver, which reads it from the scanner with a USB control request. That is why sarah has to **poll**, just like tools such as `scanbd`.

SANE reports the buttons as options in the **`Sensors`** group. On a typical flatbed scanner these are e.g. `scan`, `file`, `email`, `copy` and `extra` (type `bool`, read-only). sarah polls these options in a single goroutine (`globalWatcherLoop`) every `SARAH_POLL_INTERVAL` (default 50 ms).

```mermaid
%% diagram: watcher-loop
flowchart TD
    tick(["Ticker every SARAH_POLL_INTERVAL"]) --> devices["Devices to check:<br>devices with a watcher + devices found at startup"]
    devices --> cool{"Device in cooldown?"}
    cool -->|yes| tick
    cool -->|no| open{"Watcher connection<br>open?"}
    open -->|no| doopen["openDevice()<br>cache sensor options"]
    doopen -->|"error (e.g. device busy)"| tick
    doopen --> read
    open -->|yes| read["GetOption() per sensor"]
    read --> pressed{"Button pressed?"}
    pressed -->|no| tick
    pressed -->|yes| event["Event button-pressed"]
    event --> exists{"Watcher for<br>device:button?"}
    exists -->|no| log["Log: No watcher configured<br>SARAH_BUTTON_COOLDOWN for this button"]
    log --> tick
    exists -->|yes| scan["Close connection<br>SARAH_SCAN_COOLDOWN for the device<br>executeWatchedScan()"]
    scan --> tick
```
[Large diagram](diagrams/watcher-loop.svg)

Details:

| Behavior | Value / rule |
| :--- | :--- |
| Poll interval | `SARAH_POLL_INTERVAL`, default 50 ms, at least 10 ms (`time.NewTicker`) |
| Which options | Group `Sensors`, `IsDetectable`, type `bool` or `int` (for `int`, ≠ 0 counts as pressed) |
| Devices | Devices with a watcher plus all devices found at startup (buttons are detected and reported even without a watcher) |
| Button without watcher | Event `button-pressed` with `watcher: false`, log message, pause `SARAH_BUTTON_COOLDOWN` (1 s) for this button |
| Button with watcher | Close the connection, pause the device for `SARAH_SCAN_COOLDOWN` (2 s), scan in its own goroutine |
| Read errors | `invalid argument` is ignored. More than `SARAH_SENSOR_ERROR_LIMIT` (5) other errors in a row → close the connection, reopen on the next tick |
| Startup | Saved watchers are loaded after `SARAH_WATCHER_START_DELAY` (5 s) |

> **Note:** The driver probably only reports whether the button is pressed **right now** and does not remember a short press. With a large `SARAH_POLL_INTERVAL` a short press can then slip through between two polls. Up to about 100–200 ms this is uncritical, above that you may have to hold the button longer.

The web UI uses the `button-pressed` event: while the watcher editor is open, pressing a free button puts it straight into the "Button" field (see [[Web-UI]]).

> **Note:** The watcher keeps the connection to the scanner open permanently. A scan via `POST /scan` closes it first (`doScan`); `/config` reuses it instead of failing with "device busy". Details: [[Architecture#locking]].

## File names

The template is set in the `Filename` field (`generateFilename()`):

| Placeholder | Replaced with |
| :--- | :--- |
| `{index}` | sequence number of the scan within the current document |
| `{doc}` | number of the document |
| `{date}` | date, default `YYYYMMDD`, e.g. `20261106` (`SARAH_DATE_FORMAT`) |
| `{time}` | time, default `HHMMSS`, e.g. `171050` (`SARAH_TIME_FORMAT`) |

Rules:

- Empty template → `SARAH_FILENAME_TEMPLATE` (default `scan_{index}_{date}_{time}`).
- Only the file name counts (`filepath.Base`); path components are removed.
- A trailing `.png`, `.jpg` or `.jpeg` is removed. The extension of the chosen format (`.png` or `.jpg`) is always appended.
- The formats of `{date}` and `{time}` are Go layouts, see [[Configuration#fine-tuning]].

### Counters and `NewDoc`

`{doc}` and `{index}` are **global counters** in memory. All watchers and all scans via the API share them.

| Event | `{doc}` | `{index}` |
| :--- | :--- | :--- |
| sarah starts | 0 (1 on the first scan) | 0 |
| Scan with `NewDoc: true` | +1 | reset to 0, then +1 → 1 |
| Scan without `NewDoc` | unchanged | +1 |

This keeps multi-page documents together, for example:

| Button | Watcher | Result |
| :--- | :--- | :--- |
| `file` | `scan_{doc}_{index}_{date}_{time}`, `NewDoc: true` | `scan_4_1_….png`: first page of a new document |
| `extra` | `scan_{doc}_{index}_{date}_{time}`, without `NewDoc` | `scan_4_2_….png`, `scan_4_3_….png`: further pages |

> **Note:** The counters are not persisted. After a restart `{doc}` starts at 1 again, so file names can repeat. With `{date}` and `{time}` in the template the name stays unique anyway.

## Managing watchers

| Way | Create / change | Delete |
| :--- | :--- | :--- |
| Web UI | **Watchers** → **New watcher** or **Edit** | **Delete**, **Delete all** |
| REST | `POST /watch` (same key overwrites) | `DELETE /watch`, `DELETE /watch/all` |

See [[API-Reference#watchers]].
