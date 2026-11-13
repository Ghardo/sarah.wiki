# Reporting Scanner Problems

sarah has only been tested with a few scanners. If yours does not work properly, or if you tested one and it works, please open an issue with the **Scanner report** template. This page explains how to collect everything that is needed to find the cause, ideally in a single round.

## Check first

| Symptom | Check |
| :--- | :--- |
| Scanner not listed | Stop sarah (`sudo systemctl stop sarah`) and run `scanimage -L`. If SANE does not find the scanner either, the problem is in SANE or the USB permissions, not in sarah. Start sarah again afterwards |
| Only found with `sudo scanimage -L` | USB permissions: the user of the service needs the group `scanner` (or `lp`), see [[Installation-and-Operation]] |
| `invalid argument` or `device busy` with a device name | Use the name from `/list` or the web UI. Some backends (e.g. `pixma`) report a shorter name while the scanner is open, see [[Watchers-and-Buttons#missing-devices-and-changing-names]] |
| Scan fails on a multifunction printer | The device is busy printing or copying, or not initialized yet (e.g. no ink cartridges). Wait and try again |
| Button does nothing | Not every button reaches the computer. On multifunction printers the copy buttons are handled by the device itself. The button test below shows what arrives in sarah |
| Watcher shows "scanner missing" | The scanner was not found at the last discovery. It resumes on its own when the scanner is back, see [[Watchers-and-Buttons#missing-devices-and-changing-names]] |

## Diagnostics script

`scripts/sarah-diagnostics.sh` collects everything in one text file: system, glibc, SANE version, USB devices and their permissions, the devices and options as sarah sees them, the watchers and the last log entries. It only reads; it does not stop sarah and does not change anything.

Run it on the computer the scanner is connected to, while sarah is running:

```bash
curl -fsSLO https://raw.githubusercontent.com/Ghardo/sarah/master/scripts/sarah-diagnostics.sh
sh sarah-diagnostics.sh -b 30
```

| Option | Meaning |
| :--- | :--- |
| `-u URL` | Address of sarah, default `http://localhost:$SARAH_PORT` (port 7575) |
| `-d DEVICE` | Only this device, default: all devices from `/list` |
| `-b SECONDS` | Button test: listens this long for button presses. Press every button on the scanner one after another meanwhile |
| `-s` | Scan test: one preview scan per device (whole bed, low resolution, no file is saved) |
| `-o FILE` | Report file, default `sarah-diagnostics-<date>.txt` |

If the log section only says "insufficient permissions", run the script with `sudo` or add the user to the group `adm` or `systemd-journal`.

> **Note:** Check the report before you post it. It contains the host name, user names, paths, the environment of the service (e.g. the paths of TLS certificates) and the serial number of the scanner if the backend reports one. Replace what you do not want to publish.

### Button test

With `-b 30` the script listens to the event stream (`GET /events`) for 30 seconds and writes every `button-pressed` event into the report, for example:

```
button-pressed {"device":"genesys:libusb:001:003","sensor":"file","watcher":true}
```

In the issue, also write which buttons the scanner has and what happened for each one (e.g. "Copy: the printer copied, nothing in the report"). If a button never shows up, either the backend does not report it, or it is not in a group sarah watches (`Sensors`, or `Buttons` with `button-…`, see [[Watchers-and-Buttons#how-buttons-are-detected]]). The option table in the report shows which options the backend offers.

## SANE debug log

Only needed if the scanner is not found or scanning fails. The backend is the part of the device name before the first colon (`genesys`, `pixma`, `epson2` …). sarah has to be stopped, because it holds the scanner open:

```bash
sudo systemctl stop sarah
SANE_DEBUG_DLL=3 SANE_DEBUG_GENESYS=5 scanimage -L 2> sane-debug.txt
SANE_DEBUG_GENESYS=5 scanimage -d 'genesys:libusb:001:003' --format=png -o test.png 2>> sane-debug.txt
scanimage -d 'genesys:libusb:001:003' -A >> sane-debug.txt 2>&1
sudo systemctl start sarah
```

Replace `GENESYS` with your backend in upper case and the device name with the one from `scanimage -L`. Attach `sane-debug.txt` (it can be long) and, if the scan shows a problem, `test.png`.

## Open the issue

New issue → **Scanner report**, or directly: [new scanner report](https://github.com/Ghardo/sarah/issues/new?template=scanner-report.yml). Paste the report into the "Diagnostics report" field.

Reports about scanners that work are welcome too: they end up in the list of tested scanners.
