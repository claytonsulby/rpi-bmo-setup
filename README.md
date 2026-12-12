# rpi-bmo-setup

Setup files for the BMO handheld: a Raspberry Pi in a 3D-printed BMO case running RetroPie. It holds the per-system emulator configs, helper scripts, RetroPie menu entries and the boot splash screen, and [install.sh](install.sh) copies them into place.

## What's in it

```
rpi-bmo-setup/
├── install.sh          # pulls this repo and copies everything below into place
├── configs/            # per-system configs → /opt/retropie/configs/
├── bin/                # scripts → ~/bin/ (bmo.sh launches Guardians of Sunshine; save backup and restore)
├── retropiemenu/       # RetroPie menu entries (save backup to Google Drive, kiosk toggle, HDMI reboot)
├── runcommand.sh       # → /opt/retropie/supplementary/runcommand/
└── asplashscreen.sh    # → /opt/retropie/supplementary/splashscreen/
```

## Install

On the Pi, from this folder (optionally pass a branch name). It resets the folder to the latest commit, so local changes are lost:

```
sudo ./install.sh
```

## Where it fits

This repo is one of three BMO handheld pieces. All three are submodules of [circuit-shield.workspace](https://github.com/claytonsulby/circuit-shield.workspace), under `packages/bmo/`, next to the theme [es-theme-mo-pixel](https://github.com/claytonsulby/es-theme-mo-pixel) and the game [cpp-guardians-of-Sunshine](https://github.com/claytonsulby/cpp-guardians-of-Sunshine).

## Status

Kept in the December 2026 repo cleanup. Last pushed October 14, 2022.

## Claude rules

`.claude/settings.json` turns on the `workspace-standards` and `anything-apps` plugins from [claude-plugins](https://github.com/claytonsulby/claude-plugins), so Claude Code follows the same workspace rules here as in the other repos.
