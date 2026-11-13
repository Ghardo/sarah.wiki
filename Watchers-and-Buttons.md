# Watchers and Buttons

A **watcher** links a button on the scanner to a scan job. It consists of device, button (`WatchSensor`), options, file name template, `NewDoc`, file format and post-process (see [[Post-Processes]]), and is stored in `watchers.json` (see [[Configuration#watchersjson]]).

## How buttons are detected

The buttons of a USB scanner are usually **not an input device**: the scanner only exposes a vendor-specific USB interface, without an HID part like a keyboard. The kernel creates no `/dev/input/event*` and a button press triggers no event. The button state can only be queried through the SANE driver, which reads it from the scanner with a USB control request. That is why sarah has to **poll**, just like tools such as `scanbd`.

SANE reports the buttons as options in the **`Sensors`** group. On a typical flatbed scanner these are e.g. `scan`, `file`, `email`, `copy` and `extra` (type `bool`, read-only). sarah polls these options in a single goroutine (`globalWatcherLoop`) every `SARAH_POLL_INTERVAL` (default 50 ms).

The `pixma` backend (Canon PIXMA multifunction devices) works differently:

- The buttons are in the group **`Buttons`**: `button-1`, `button-2` (type `int`, ≠ 0 = pressed). The other options there (`original`, `target`, `scan-resolution`, `document-type`, `adf-status`, `adf-orientation`) describe the press and are not offered as buttons.
- The button state has to be fetched first by setting the option `button-update` (type button). sarah does this on every poll before reading the buttons.
- The backend keeps a press until the device is opened again, so sarah closes the connection after every detected press and reopens it on the next tick.

Which options count as buttons is decided by `isWatchableButton()` in `src/devices.go` (the web UI uses the same rule in `sensorOptions()`).

```mermaid
%% diagram: watcher-loop
flowchart TD
    tick(["Ticker every SARAH_POLL_INTERVAL"]) --> sync["syncWatcherDevices():<br>move or pause watchers"]
    sync --> paused{"Watcher paused and<br>SARAH_DISCOVERY_INTERVAL over?"}
    paused -->|yes| discover["discoverDevices()"]
    paused -->|no| devices
    discover --> devices["Devices to check:<br>all present devices"]
    devices --> cool{"Device in cooldown?"}
    cool -->|yes| tick
    cool -->|no| open{"Watcher connection<br>open?"}
    open -->|no| doopen["openDevice()<br>cache buttonOptions()"]
    doopen -->|"device busy"| tick
    doopen -->|"other error"| gone["markGone():<br>no longer polled"]
    gone --> tick
    doopen --> read
    open -->|yes| read["button-update if present,<br>GetOption() per button"]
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
| Which options | Group `Sensors`, or group `Buttons` with a name starting with `button-` (pixma); `IsActive`, `IsDetectable`, type `bool` or `int` (for `int`, ≠ 0 counts as pressed) |
| Devices | All present devices of the last discovery (buttons are detected and reported even without a watcher). Devices of paused watchers are not polled |
| Button state fetched first | If the device has an option `button-update` (pixma), it is set before reading. After a press the connection is closed, because the backend keeps the press until the device is opened again |
| Button without watcher | Event `button-pressed` with `watcher: false`, log message, pause `SARAH_BUTTON_COOLDOWN` (1 s) for this button |
| Button with watcher | Close the connection, pause the device for `SARAH_SCAN_COOLDOWN` (2 s), scan in its own goroutine |
| Read errors | `invalid argument` is ignored. More than `SARAH_SENSOR_ERROR_LIMIT` (5) other errors in a row on a device (counted across ticks) → close the connection, reopen on the next tick |
| Open errors | `device busy` → try again on the next tick, without a log message. Any other error → the device is removed from the present devices (one log message) and no longer polled until a discovery finds it again |
| Startup | Saved watchers are loaded after `SARAH_WATCHER_START_DELAY` (5 s) |

> **Note:** The driver probably only reports whether the button is pressed **right now** and does not remember a short press. With a large `SARAH_POLL_INTERVAL` a short press can then slip through between two polls. Up to about 100–200 ms this is uncritical, above that you may have to hold the button longer.

## Missing devices and changing names

A watcher whose scanner is not connected is **paused**: it stays in `watchers.json`, but its device is not polled. The web UI shows it as "scanner missing – paused", `GET /watch/list` returns `device_present: false`. While a watcher is paused, sarah looks for the devices again every `SARAH_DISCOVERY_INTERVAL` (default 30 s). As soon as the device is back, the watcher resumes on its own.

SANE device names are not stable, so sarah does not only look for the exact name (`deviceRegistry` in `src/devices.go`):

| Case | Example | What sarah does |
| :--- | :--- | :--- |
| New USB address after plugging in again | `genesys:libusb:001:003` → `genesys:libusb:001:005` | The watcher stores vendor and model of its device (`DeviceVendor`, `DeviceModel`). A present device of the same backend, vendor and model takes over the watcher; key and `Device` are rewritten in `watchers.json` |
| Serial missing while the device is open | `pixma:04A9176D_3F0181` is listed as `pixma:04A9176D` while sarah or another program holds it open | `/list` keeps the full name; `/config`, `/scan`, `/preview` and `/watch` map the short name to the full one |
| Watcher from before vendor and model were stored | `watchers.json` without `DeviceVendor` | The only present device of the same backend takes over the watcher once; vendor and model are stored then |

> **Note:** Two scanners of the same model on one computer cannot be told apart this way. If one of them is missing, its watcher may move to the other one.

> **Note:** A discovery holds `saneDeviceMutex`. With the `pixma` backend it takes about 5 s, because pixma also searches the network for scanners; the button polling of all devices pauses for that time. If no network scanner is used, `networking=no` in `/etc/sane.d/pixma.conf` makes it faster.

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
