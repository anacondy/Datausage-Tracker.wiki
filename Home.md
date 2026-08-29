# DataUsageTracker — Quick Command Sheet

Low-power data-usage tracker for **Windows / Linux (Arch + KDE Plasma) / macOS**.
Everything runs locally; nothing is uploaded anywhere. Full docs: `README.md`, `docs/ONE_LINERS.md`.

## Install (stable, v1.0.2)

Linux / Arch / KDE Plasma (no root):

```bash
curl -fsSL https://github.com/anacondy/Datausage-Tracker/releases/download/v1.0.2/install-linux.sh | bash
```

macOS:

```bash
curl -fsSL https://github.com/anacondy/Datausage-Tracker/releases/download/v1.0.2/install-macos.sh | bash
```

Windows (PowerShell):

```powershell
iwr -useb https://github.com/anacondy/Datausage-Tracker/releases/download/v1.0.2/install-windows.ps1 | iex
```

Checksums: `SHA256SUMS.txt` on the v1.0.2 release page.

## Linux — lifecycle

```bash
systemctl --user status datausage-tracker.timer            # status + last run
systemctl --user start datausage-tracker.service           # sample now
journalctl --user -u datausage-tracker.service -f          # live log
curl -fsSL https://github.com/anacondy/Datausage-Tracker/releases/download/v1.0.2/install-linux.sh | bash -s -- stop        # pause, keep data
curl -fsSL https://github.com/anacondy/Datausage-Tracker/releases/download/v1.0.2/install-linux.sh | bash -s -- uninstall   # remove, keep data
curl -fsSL https://github.com/anacondy/Datausage-Tracker/releases/download/v1.0.2/install-linux.sh | bash -s -- purge-data  # delete logs
```

Optional: `sudo loginctl enable-linger $USER` (keep timer alive while logged out); `sudo pacman -S libnotify` (desktop notifications).

## macOS — lifecycle

```bash
launchctl list | grep datausage                                        # status
launchctl start com.datausage.tracker                                  # sample now
launchctl unload -w ~/Library/LaunchAgents/com.datausage.tracker.plist # stop
launchctl load  -w ~/Library/LaunchAgents/com.datausage.tracker.plist  # start
```

## Windows — lifecycle (PowerShell)

```powershell
schtasks /Run /TN DataUsageTracker                                     # sample now
iwr -useb https://github.com/anacondy/Datausage-Tracker/releases/download/v1.0.2/install-windows.ps1 -OutFile "$env:TEMP\iw.ps1"
& "$env:TEMP\iw.ps1" -Status                                           # status
& "$env:TEMP\iw.ps1" -Uninstall                                        # remove
```

## See your numbers

Linux / macOS (bash):

```bash
column -s, -t ~/DataUsageLogs/DataUsage_Log.csv
tail -n 1 ~/DataUsageLogs/DataUsage_Log.csv | awk -F, '{printf "so far: %.2f MB (down %.2f / up %.2f)\n",$10/1048576,$8/1048576,$9/1048576}'
awk -F, 'NR>1{t+=$7} END{printf "sum of deltas: %.2f MB\n",t/1048576}' ~/DataUsageLogs/DataUsage_Log.csv
python3 ~/.local/share/datausage-tracker/data_tracker.py --snapshot    # Linux only
xdg-open ~/.local/share/datausage-tracker/dashboard.html               # GUI: drag CSV onto drop zone (macOS: open …)
```

Windows (PowerShell):

```powershell
Import-Csv "$env:USERPROFILE\DataUsageLogs\DataUsage_Log.csv" | Format-Table
$c = Import-Csv "$env:USERPROFILE\DataUsageLogs\DataUsage_Log.csv" | Select -Last 1; "so far: {0:N2} MB" -f ($c.Lifetime_Total/1MB)
Start-Process "$env:USERPROFILE\DataUsageTracker\ui\index.html"        # GUI: drag CSV onto drop zone
```

## FAQ

- **No process / empty System Monitor** — by design: Linux/macOS run a ~50 ms oneshot every 30 min (systemd timer / launchd agent); Windows uses a scheduled task. Nothing resident → ~0 RAM idle.
- **First CSV row is huge** — first sample counts adapter traffic since boot (Linux/macOS) or since install (Windows); later rows are per-interval deltas.
- **Firefox "add-ons cannot be verified"** — unrelated Firefox extension-signing notice; dismiss, not from the tracker.
- **vim E325 ATTENTION / swap popup** — CSV open in two editors; press `Q`, quit the extra vim; delete stale swap (`rm ~/.cache/vim/swap/*.swp`) if it persists.
- **Track while logged out (Linux)** — `sudo loginctl enable-linger $USER`.
