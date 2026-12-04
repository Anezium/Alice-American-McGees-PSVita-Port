# American McGee's Alice for PS Vita — v1.0

The first public release of this unofficial native port. It runs the Looking Glass engine on PS Vita and
requires the game files from your own English 2011 PC edition. Neither the PC files nor the Sony shader
compiler are included. Follow the [installation guide](README.md#install).

## Highlights

- Dedicated **PS Vita Controls** screen, adjustable stick deadzone and a working **Always Run** option.
- Optional original French, German and Spanish packs, with accented subtitles and shared Vita saves.
  French was verified on Vita. German and Spanish were checked on a computer only.
- The original PC World Map appears during loads, with the destination badge, localized title and progress
  lights. It reads the artwork from the player's PK3 files.
- One VPK, with an optional **30 FPS** limit in **Game Options**. The default is **Off**. Apply the change
  and restart to switch modes.
- Extra pages in the save and load menu, with save previews.
- Optimized loading, death retries, character rendering in busy scenes, and the opening fall, compared with earlier private Vita builds.
- Scenery flames in Royal Rage, Battle Royale and Fortress of Doors. Selected background mushrooms animate
  in Centipede's Sanctum and Caterpillar's Plot. The former was checked on an earlier Vita build and the
  latter on a computer.
- Recovery from stale archive handles after a PS-button suspend, including when a level is loading.

## What was tested

An earlier build loaded and sampled all 36 maps for 60 seconds each on Vita. The build immediately
before the World Map also passed Frame Limit tests in both modes across restarts and suspend/resume.
The exact final executable was checked uncapped on Vita across chapter loads, a Labyrinthine Revenge
death retry, an in-game manual save load, the authored Dementia → Pandemonium exit, and a French World Map load.

These are targeted tests, not a full Vita playthrough. We have not tested a fresh VitaShell install,
rerun 30 FPS mode on the final executable, or done an attended play and audio check of the final build,
including both films.

## Known limitations and ongoing work

Expect occasional drops below 30 FPS, longer loads, and some visual differences from PC. Original PC
saves cannot be imported. The next priorities are smoother heavy fights, shorter loading and checkpoint
pauses, and selected visual parity improvements. See the [known limitations and ongoing work](KNOWN-ISSUES.md)
for test scope, compatibility, and reports still being investigated.

## Downloads

| File | Contents |
| --- | --- |
| `AmericanMcGeesAlice.vpk` | Native PS Vita port. Title ID `ALICELG01`, Vita version `01.00` |
| `alice-lgpl-v1.0.tar.gz` | Corresponding LGPL library sources and material to relink the build |
| `THIRD_PARTY_NOTICES-vita.txt` | Third-party licence and attribution notices |
| `SHA256SUMS` | Checksums for these three files |

[Engine source at the release commit](https://github.com/Anezium/LookingGlass-PSVita/tree/8779401052fe8a0804a0fb1679046dc44d706286)

American McGee's Alice belongs to Electronic Arts. This project is not affiliated with or endorsed by
Electronic Arts, Sony or the Looking Glass project.
