# RAM//CLEANER

**A memory cleaner and system watchdog for Windows with a cyberpunk interface.**
One small `.exe`, no installer, no dependencies, no telemetry.

[Русская версия](README.ru.md)

> **Status: beta.** Verify it on your own machine before relying on it, and save your work before the first run.
> <!-- Update after testing, for example: "Tested on Windows 11 x64, 32 GB RAM, NVIDIA RTX 3060." -->

<!-- Add screenshots here: docs/home.png, docs/graph.png, docs/watch.png, docs/log.png, docs/settings.png -->

---

## What it does

RAM//CLEANER frees physical memory the way tools like Windows Memory Cleaner do, and adds what those tools lack: you choose which programs to close first, a one-click Game Mode, a freeze diagnostic, a process and network watcher, and a journal of everything it did.

### Memory cleaning
Eight independent cleanup areas, each can be switched on or off:

| Area | What it does |
|---|---|
| Working sets | Trims memory held by running programs |
| System file cache | Trims the cache Windows keeps for system files |
| Modified file cache | Flushes pending disk writes on fixed drives |
| Modified page list | Writes modified pages to disk and moves them to standby |
| Registry cache | Flushes registry hives from memory |
| Combined page list | Flushes the page-combining list |
| Standby list (low priority) | Drops the lowest-priority cached pages |
| Standby list (full) | Drops all cached pages. **Off by default**, because it makes Windows re-read data from disk |

Automatic cleanups never use the full standby list and never close programs.

### Close what you don't need
- A list of your running programs sorted by memory use.
- **Hover** a program to see what it is: built-in descriptions for popular apps, file properties for the rest, and a short advice (keep / close).
- Tick programs to close before the cleanup. Windowed apps get a normal close request, so they can ask to save. Background apps are force-closed only after you confirm.
- **Exclusions:** right-click a program to protect it. Neither the button nor Game Mode will close it.

### Game Mode
Save a selection once, then toggle Game Mode with one button: the saved programs are closed and memory is cleaned. Press again to turn it off and start the closed programs back.

### Automation
- Clean when free memory drops below 10 / 15 / 20 / 30 %.
- Clean every 1 / 2 / 3 hours.
- **Pause automatic cleanups during fullscreen games** (can be turned off).
- Global hotkey of your choice for a memory-only cleanup.
- Tray icon showing used memory in percent. Left click opens, middle click cleans, right click opens a menu.
- Optional start with Windows (minimized to tray, no UAC prompt).

### Monitoring
- Physical and virtual memory gauges.
- CPU and GPU load and temperature on the main screen.
- Memory graph for the last hour with markers for cleanups.
- Cleanup counter: how many times you cleaned and how much memory was gained in total.
- **Memory hog detector:** warns when a process keeps growing (300 MB or more in 10 minutes without releasing memory). A hint, not a proof of a leak.

### Watch tab
- Processes with high average CPU over 5 minutes.
- **Connections view:** which program talks to which address, with speed and total traffic.
- Flags suspicious signs: long high CPU use, constant traffic, ports often used by crypto miners, programs running from a temp folder, system-like names outside the Windows folder.
- Click a row to open the program's folder.

> **This is not an antivirus.** A flag means "worth a look", not "malware". Check suspicious files with Windows Defender.

### Freeze diagnostics
A separate thread checks every 50 ms whether the system "stalled". When a pause longer than your limit (200 / 300 / 500 / 1000 ms) happens, a journal entry records CPU load, free memory, paging rate, disk activity, driver time (DPC and interrupts), the busiest programs, and a **likely cause** (driver, low memory, disk, CPU load, or "no obvious cause").
It cannot see a low FPS caused by the game or the GPU itself.

### Journal
The last 300 events (cleanups and freezes) with filters. Stored locally in `%APPDATA%\RamCleaner.log`.

### Look and feel
Russian, Ukrainian and English interface. Four color themes (Cyberpunk, Matrix, Sunset, Light), three shape styles, optional sound after a cleanup, HiDPI aware.

---

## Requirements
- Windows 10 or 11, 64-bit.
- Administrator rights (the app asks once at launch). Cleaning system memory lists requires them.
- Optional: an NVIDIA GPU (GPU load and temperature) and [MSI Afterburner](https://www.msi.com/Landing/afterburner) running with "CPU temperature" enabled in monitoring (CPU temperature). Without them those values show "—".

## Installation
1. Download `RamCleaner.exe` from the Releases page.
2. Put it in a permanent folder, for example `C:\Tools\RamCleaner`.
3. Run it and accept the administrator prompt.

There is nothing to install. To remove it: turn off autostart in Settings, close the app from the tray menu, and delete the `.exe` and the `RamCleaner.*` files in `%APPDATA%`.

## Quick start
1. Open the app and press **CLEAN** with nothing ticked: only memory is cleaned.
2. Tick programs you don't need and press **CLEAN** again.
3. Press **SAVE SELECTION**, then use **GAME MODE** before you play.
4. Turn on automatic cleanup and autostart in Settings if you want.

---

## Privacy and safety
- No telemetry and no network connections of its own. Everything stays on your PC. You can verify that in the source.
- It reads the list of processes, their file properties, system counters and the TCP connection table.
- It writes only: `%APPDATA%\RamCleaner.json` (settings), `%APPDATA%\RamCleaner.log` (journal), and a scheduled task named `RamCleaner` if you enable autostart.
- System libraries are loaded only from `System32`.
- It never deletes files and never changes system settings other than the optional autostart task.

## Known limitations
- Cleaning memory rarely makes a PC faster. Windows uses free memory as a cache, and after a cleanup it has to be refilled. It helps most after heavy sessions or when you close heavy programs. Don't run it every few minutes.
- The cleaning uses native Windows calls that are only partially documented (`NtSetSystemInformation`). Their behavior can change between Windows versions.
- The executable is **not code-signed**, so antivirus or SmartScreen may warn about it. Compare the file with a build from source if in doubt.
- Fullscreen games are detected heuristically. A fullscreen video can also pause automatic cleanups.
- Network statistics cover TCP only (no UDP or QUIC), loopback is ignored.
- GPU data supports NVIDIA only. CPU temperature needs MSI Afterburner.
- Force-closing a background program loses its unsaved data. Read the confirmation.

---

## Build from source
Requires Go 1.24 or newer. No third-party modules.

```bash
go build -trimpath -ldflags "-H windowsgui" -o RamCleaner.exe .
```

Cross-compiling from Linux or macOS:

```bash
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags "-H windowsgui" -o RamCleaner.exe .
```

The icon and the administrator manifest are embedded through the prebuilt `rsrc_windows_amd64.syso`. To regenerate it:

```bash
python3 icon.py                                  # creates app.ico (needs Pillow)
llvm-rc /FO app.res app.rc
llvm-cvtres /machine:x64 /out:rsrc_windows_amd64.syso app.res
```

### Project layout
| File | Purpose |
|---|---|
| `main.go` | Window, drawing, settings, cleanup logic, tray, hotkey |
| `sys.go` | Windows API bindings: memory, processes, sensors, sound |
| `watch.go` | Process and network watcher |
| `journal.go` | Journal, freeze diagnostics, performance counters |
| `autostart.go` | Start with Windows through Task Scheduler |
| `text.go` | Translations and program descriptions |
| `app.manifest`, `app.rc`, `app.ico` | Icon and administrator manifest |

## Ideas for the future
- Profiles for Game Mode (for example "Games" and "Work").
- Automatic Game Mode when a chosen game starts.
- UDP and per-process network statistics.
- Temperature sensors without third-party tools.
- Settings export and import.

Contributions and bug reports are welcome. When you report a problem, please include your Windows version, what you clicked, what you expected, what happened, and the `RamCleaner.log` file if it is related.

## Credits
The idea of the cleanup areas comes from [Windows Memory Cleaner](https://github.com/IgorMundstein/WinMemoryCleaner) by Igor Mundstein (GPL-3.0). RAM//CLEANER is an independent implementation written from scratch and contains none of its code.

## License
<!-- Choose a license and add a LICENSE file, for example MIT. Then write it here. -->
