# FrostBoost

A Windows cleanup and optimization tool with a rain-on-glass interface, built with Python and PySide6.

## Features

| Page | What it does |
| --- | --- |
| Home | Processor, memory and drive gauges, biggest memory users, one-click Tune up |
| System | System summary, drive health, installed updates, shortcuts to Windows settings |
| Power | High performance, Ultimate performance, Balanced, restore previous plan |
| Optimize | Reversible responsiveness, background and gaming tweaks, hibernation on or off |
| Startup apps | Enable or disable startup apps, disable all, restore |
| Tweaks | File extensions, hidden files, suggestions, advertising ID, game recording |
| Cleaner | Temp files, browser and system caches, Recycle Bin, duplicate downloads |
| Processes | View running processes and end a selected one |
| Network | Ping test, network details, connections, Winsock reset |
| Repair | SFC, DISM, drive check, restore point |
| Tools | DNS flush, Game Mode, SSD TRIM, largest files |
| Settings | Sounds, animations, rain, blur, accent colour, cleanup options |

## Requirements

- Windows 10 or 11

## Run from source

```
python -m pip install PySide6 psutil
python frostboost.py
```

## Before you use it

- Deleted temp files, caches and Recycle Bin contents **cannot be recovered**.
- **Tune up** deletes temp files, flushes DNS, switches to High performance and applies the recommended tweaks. It asks first.
- Some actions need administrator rights. Use **Restart as administrator** at the top of the window.
- Create a restore point (Repair page) before changing several settings.
- Disabled startup apps are switched off, not deleted, so you can turn them back on.
- Some tweaks only apply after you sign out or restart, and their effect varies between PCs.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Esc | Cancel a scan or cleanup |
| Ctrl+H | Show recent cleanup and tune-up history |

## Settings and data

FrostBoost keeps its files in `%APPDATA%\FrostBoost`. Close the app before editing `settings.json`.

```
"exclude": ["*.log"],
"min_age_hours": 2
```

`exclude` lists file or folder patterns that temp and cache cleaning will skip. `min_age_hours` keeps files newer than that many hours.

## Tests

```
python -m unittest test_frostboost
```

The tests replace the Windows registry and sound modules with stand-ins, so they do not change your PC.

## Troubleshooting

- **Windows warns about the .exe:** it is not code-signed. Only run copies from a source you trust.
- **The old icon still shows:** Windows caches icons. Copy the .exe to another folder.
- **The app feels heavy:** turn off Moving rain and Tab animations in Settings.
- By Inevitable
