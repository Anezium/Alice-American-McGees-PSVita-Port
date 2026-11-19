# American McGee's Alice on PS Vita

An unofficial native port of American McGee's Alice (2000) to the PlayStation Vita. It runs
[Looking Glass](https://github.com/looking-glass-project/LookingGlass), an open-source reimplementation of the
game's engine written in Rust, compiled for the Vita with vitaGL.

**No game data is included.** You need your own copy of the game's PC files. The only original artwork in the
VPK is its LiveArea page (background, icon and start card); see [CREDITS.md](CREDITS.md).

> Status: release candidate, not published yet. The first release will appear under
> [Releases](../../releases).

## What you need

- A PS Vita that can run homebrew (HENkaku, h-encore or Ensō), with VitaShell. The PS TV is untested.
- The shader compiler `libshacccg.suprx` in `ur0:data/`. If you have played another vitaGL port, it is
  probably already there. Otherwise, extract it with [ShaRKBR33D](https://github.com/Rinnegatamante/ShaRKBR33D).
- The six game archives from the `base` folder of the 2011 PC edition of American McGee's Alice (English).
- About 700 MB free on `ux0:` (660 MB of game data, plus the app and its shader cache).

## Install

1. Download `AmericanMcGeesAlice.vpk` from the latest release and install it with VitaShell.
2. Create the folder `ux0:data/alice/base/` and copy these six files into it, keeping their names:

   | File | Size (bytes) |
   |---|---:|
   | `pak0.pk3` | 289,276,327 |
   | `pak1_large.pk3` | 157,856,770 |
   | `pak2.pk3` | 102,269,403 |
   | `pak3.pk3` | 93,026,431 |
   | `pak4_english.pk3` | 49,731 |
   | `pak5_mod.pk3` | 18,133,775 |

   VitaShell's FTP server or USB mode both work. `pak0_low.pk3` does not replace `pak0.pk3`.
   SHA-256 hashes of the tested files are in [INSTALL-CHECK.md](INSTALL-CHECK.md) if you want to check your copy.
3. Close VitaShell and start **American McGee's Alice** from LiveArea.

### Updating from an earlier build

1. Back up `ux0:data/alice/private/` (saves and settings).
2. Delete the old bubble from LiveArea first, then install the new VPK. Installing over an existing bubble keeps
   the old LiveArea pictures.
3. Delete `ux0:data/alice/private/vita_renderer.json` if it exists. The game then uses the settings built into
   this version. An older file can turn off newer improvements without any message.
4. Leave the `saves` folder in place. Your saves keep working.

The first launch builds the shader cache and takes longer than later launches. If a file is missing, the game
shows the folder and the missing names, then exits when you press OK. If the shader compiler is missing, it says so
and exits too.

## Controls

| Button | In game |
|---|---|
| Left stick | Move. Push it partway to walk, all the way to run |
| Right stick | Look |
| R | Primary attack |
| L | Alternate attack |
| Cross | Jump, climb, swim up. Confirm in menus |
| Square | Interact, use |
| Triangle | Retry, skip a scene |
| Circle | Dive, swim down. Back in menus |
| D-pad left / right | Previous / next toy |
| D-pad up | Cheshire Cat hint |
| D-pad down | Inventory |
| Select | Chapter chooser |
| Start | Pause menu (save, load, options) |

The touch screen also works in menus.

## Saves and settings

Saves, settings and the shader cache live in `ux0:data/alice/private/`. Back up that folder before you update.
Saves from the PC version are not compatible. Deleting the app from LiveArea leaves `ux0:data/alice/` in place;
delete that folder yourself to remove the game data and saves.

## Performance

Most maps run between 20 and 30 fps, at 0.75 render scale. Big fights and explosions can still
slow it down. Making it faster is the main work after the first release; see [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

## Source code and licences

- Engine source for this port: [Anezium/LookingGlass-PSVita](https://github.com/Anezium/LookingGlass-PSVita), a fork of
  Looking Glass with the Vita backend.
- Every release ships the third-party notices and the LGPL relink bundle next to the VPK.
  See [CREDITS.md](CREDITS.md).

American McGee's Alice and its content belong to Electronic Arts. This project is not affiliated with or endorsed
by Electronic Arts, Sony or the Looking Glass project.
