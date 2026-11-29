# James Cupps' Scoop bucket

[![Tests](https://github.com/jamesccupps/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/jamesccupps/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/jamesccupps/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/jamesccupps/scoop-bucket/actions/workflows/excavator.yml)

My Windows apps for [Scoop](https://scoop.sh), the command-line installer. Every app here is open source (MIT) and
downloaded straight from its own GitHub release. Each download is checked against the SHA-256 the release
publishes (NoteForge publishes none, so its hash is taken from the file when a new version is picked up).

## Install

```pwsh
scoop bucket add jamesccupps https://github.com/jamesccupps/scoop-bucket
scoop install jamesccupps/slate
```

Update everything with `scoop update *`.

## Apps

| App | Install | What it is |
|---|---|---|
| [Slate](https://github.com/jamesccupps/Slate) | `scoop install jamesccupps/slate` | Fast, simple Notepad replacement that opens files of any size instantly |
| [PingerPlot](https://github.com/jamesccupps/PingerPlot) | `scoop install jamesccupps/pingerplot` | Network path monitor like mtr/WinMTR, with loss, latency and jitter per hop |
| [Protect Panes](https://github.com/jamesccupps/UnifiCameraViewer) | `scoop install jamesccupps/protectpanes` | UniFi Protect live view: each camera in its own borderless window |
| [UniFi Stock Watcher](https://github.com/jamesccupps/UnifiStockWatcher) | `scoop install jamesccupps/unifistockwatcher` | Alerts you when a UniFi product is back in stock on the Ubiquiti Store |
| [HVAC Network Scanner](https://github.com/jamesccupps/HVAC-Network-Scanner) | `scoop install jamesccupps/hvac-network-scanner` | Read-only discovery and audit of building automation networks |
| [NetSentinel](https://github.com/jamesccupps/NetSentinel) | `scoop install jamesccupps/netsentinel` | Network monitor and intrusion detection (needs Npcap) |
| [NoteForge](https://github.com/jamesccupps/NoteForge) | `scoop install jamesccupps/noteforge` | Encrypted, offline, OneNote-style notes |
| [Driftwatch](https://github.com/jamesccupps/Driftwatch) | `scoop install jamesccupps/driftwatch` | Finds changes AI coding agents made without saying, and lists every refusal and safety flag |

Settings and data stay in each app's usual folder in your profile (`%APPDATA%`, `%LOCALAPPDATA%` or
`.netsentinel`), so they survive Scoop updates and uninstalls.

[HW Blackbox](https://github.com/jamesccupps/HW-Blackbox) isn't here on purpose: it runs as a Windows service and
its installer needs administrator rights, which Scoop's per-user installs and updates can't handle cleanly. Install it
from its [latest release](https://github.com/jamesccupps/HW-Blackbox/releases/latest).

## How it stays current

The Excavator workflow checks every app's latest GitHub release every 4 hours and updates the manifest's version, URL
and hash on its own. A changed hash for a version that is already out is never accepted automatically: these
apps don't replace published files. GitHub pauses scheduled workflows after 60 days without a commit here; if
updates stop arriving, the Actions tab has a button to turn Excavator back on. Something wrong with a manifest? [Open an issue](https://github.com/jamesccupps/scoop-bucket/issues).
