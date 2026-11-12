# Installation and Operation

## systemd service

Template: `systemd/sarah.service`

```ini
[Unit]
Description=Sarah Scanner Service
After=network.target

[Service]
Type=simple
User=pi
Group=scanner
WorkingDirectory=/home/pi/sarah
ExecStart=/home/pi/sarah/sarah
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
Environment="SARAH_POST_PROCESS_DIR=/home/pi/sarah/post-process"
Environment="SARAH_POLL_INTERVAL=50ms"

[Install]
WantedBy=multi-user.target
```

Setup:

```bash
sudo cp systemd/sarah.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now sarah
```

| Setting | Meaning |
| :--- | :--- |
| `Group=scanner` | Access to the USB scanner |
| `WorkingDirectory` | Relative paths (`watchers.json`, `locales/`, `post-process/`) are resolved against it |
| `TZ=UTC` | Time zone for `{date}` and `{time}` in file names, set it to your own |
| `Restart=on-failure` | Restart 5 s after a crash |

More variables, including the fine tuning such as `SARAH_POLL_INTERVAL`: [[Configuration]]. Variables for post-processes (e.g. `PDF_TARGET_DIR`, `KEEP_IMAGE` of the example script) go here as well, post-processes inherit the environment (see [[Post-Processes#environment-variables]]). The web UI is enabled without any extra entry; sarah reads custom language files from `/home/pi/sarah/locales/` (see [[Languages]]). The service `PATH` is short; interpreters installed with mise etc. need an absolute path in the shebang (see [[Post-Processes#dependencies-and-path]]).

> **Note:** After starting, sarah waits `SARAH_WATCHER_START_DELAY` (default 5 seconds) before the saved watchers are loaded and the HTTP server starts (`initializePersistentWatchers`).

## Finding out how sarah is running

```bash
systemctl status sarah
PID=$(pgrep -x sarah)
cat /proc/$PID/cgroup            # 0::/system.slice/sarah.service → systemd service
sudo cat /proc/$PID/environ | tr '\0' '\n' | grep -E 'SARAH|TZ'
```

Without systemd, sarah can be started manually with `sarah.sh` (sets port, scan folder, TLS and time zone).

## Update and rollback

```bash
cd /home/pi/sarah
cp sarah sarah.old                 # backup
chmod +x sarah.new && mv sarah.new sarah   # new binary, copied as .new via scp beforehand
sudo systemctl restart sarah

# back to the old version
mv sarah.old sarah && sudo systemctl restart sarah
```

`watchers.json` and `post-process/` are kept during updates. When updating from 2.8.0 or older to 2.9.0, move the existing script to `post-process/`, see [[Post-Processes#migrating-from-sarah_post_scan_process]].

> **Note:** Up to 2.9.0 the binary was called `sarah-pi4`, now it is `sarah` (built as `dist/sarah-linux-<target>`, see [[Quick-Start#targets]]). When switching, copy the new binary as `sarah`, set `ExecStart=/home/pi/sarah/sarah` in `/etc/systemd/system/sarah.service`, run `sudo systemctl daemon-reload` and restart. The old `sarah-pi4` can be deleted afterwards.

## Logs

```bash
journalctl -u sarah -f
```

| Message | Meaning |
| :--- | :--- |
| `Web UI enabled at /ui/` | Web UI embedded and active |
| `Web UI not available: frontend was not built into this binary` | Binary built without `mise run ui` |
| `Web UI disabled (SARAH_UI_ENABLED=false)` | Disabled on purpose |
| `Initial discovery: Found 1 devices: [...]` | Devices found when the watcher loop starts |
| `Button Event detected: Device='…', Button='…'` | Button detected |
| `No watcher configured for button '…'` | Button without a watcher |
| `Watcher poll error (…): …` | Device not reachable (not connected, busy) |
| `Post-processes: 1 configured in …` | Post-process directory at startup |
| `Post-process '…' finished successfully` | Post-process ok, more messages in [[Post-Processes#log-messages]] |
| `Note: SARAH_POST_SCAN_PROCESS is no longer used` | Old variable still in the unit, can be removed |

> **Note:** The device list of the watcher loop is determined only once at startup. A scanner connected later requires a restart of the service.

> ⚠️ **Security:** sarah has no authentication. Anyone who can reach the port can scan and change watchers. Only run it in your own network or behind a reverse proxy with authentication. With nginx, disable buffering for `/events` (sarah sends `X-Accel-Buffering: no`).
