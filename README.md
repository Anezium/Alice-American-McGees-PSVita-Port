# American McGee's Alice on PS Vita

An unofficial native port of American McGee's Alice (2000), built on the open-source
[Looking Glass](https://github.com/looking-glass-project/LookingGlass) engine. **v1.0 is the first public release.**

The VPK does not include the PC game files or the Sony shader compiler. See [Credits and licences](CREDITS.md)
for the LiveArea artwork and third-party notices.

## What you need

- A homebrew-enabled PS Vita with VitaShell. PlayStation TV has not been tested.
- `libshacccg.suprx` at `ur0:data/libshacccg.suprx`. If it is missing, extract it from your console with
  [ShaRKBR33D](https://github.com/Rinnegatamante/ShaRKBR33D).
- Your own English 2011 PC edition of American McGee's Alice. The six required PK3s are listed below.
- About 700 MB free on `ux0:` for the base game, port and shader cache. Optional language packs take extra space.

## Install

1. Download `AmericanMcGeesAlice.vpk` from [Releases](https://github.com/Anezium/Alice-American-McGees-PSVita-Port/releases) and install it with VitaShell.
2. Copy these six files from the PC game's `base/` directory to `ux0:data/alice/base/`, keeping their names.

   | File | Size (bytes) |
   | --- | ---: |
   | `pak0.pk3` | 289,276,327 |
   | `pak1_large.pk3` | 157,856,770 |
   | `pak2.pk3` | 102,269,403 |
   | `pak3.pk3` | 93,026,431 |
   | `pak4_english.pk3` | 49,731 |
   | `pak5_mod.pk3` | 18,133,775 |

   `pak0_low.pk3` does not replace `pak0.pk3`. See [file sizes and SHA-256 checksums](INSTALL-CHECK.md)
   to check your copy. An installer or homebrew catalogue can install the VPK but cannot supply the PC files.
3. Close VitaShell and launch **American McGee's Alice** from LiveArea. First launch can take longer while
   shaders are prepared. If a required file is missing, the game reports its expected location.

### Optional languages

Copy the original pack into `ux0:data/alice/base/loc/`. Use `base_f.pk3` for French, `base_g.pk3` for German
or `base_s.pk3` for Spanish. Keep all six base files in `ux0:data/alice/base/`.

In **Game Options**, set **Language**, select **Apply**, then restart the game. **Auto** uses your Vita's
system language if its pack is installed and otherwise falls back to English. French was tested on Vita.
German and Spanish were tested on a computer only. Vita saves can be shared across languages.

### Updating from a private test build

Back up `ux0:data/alice/private/` first. Remove the old LiveArea bubble before installing v1.0 if it shows a
higher test version or uses a different LiveArea layout. Leave `ux0:data/alice/` and your saves in place.
If an old `vita_renderer.json` exists under `private/`, move it out of that directory to use the release's
built-in settings. PC saves cannot be imported.

## Default controls

| Input | Action |
| --- | --- |
| Left stick | Move. Push partway to walk or all the way to run |
| Right stick | Look |
| R / L | Primary / alternate attack |
| Cross | Jump, climb, swim up, confirm |
| Square | Interact or use |
| Triangle | Retry or skip a scene |
| Circle | Dive, swim down, go back |
| D-pad left / right | Previous / next toy |
| D-pad up / down | Cheshire Cat hint / inventory |
| Select | Chapter chooser |
| Start | Pause menu |

The touch screen also works in menus. Use **PS Vita Controls** to remap buttons. **Game Options** includes
**Always Run**, **Stick Deadzone** and **Frame Limit**. Frame Limit is **Off** by default. To use the optional
**30 FPS** cap, select it, choose **Apply**, then restart the game.

## Release and source

See the [v1.0 release notes](RELEASE-NOTES-v1.0.md) and [known limitations and ongoing work](KNOWN-ISSUES.md). The game does not
hold 30 fps in all scenes.

The [engine source for this build](https://github.com/Anezium/LookingGlass-PSVita/tree/8779401052fe8a0804a0fb1679046dc44d706286)
is in the Looking Glass Vita fork. The LGPL source and relink bundle and third-party notices accompany the VPK.
See [Credits and licences](CREDITS.md).
