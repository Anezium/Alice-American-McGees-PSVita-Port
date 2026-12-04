# American McGee's Alice for PS Vita — v1.0

The first public release of this unofficial native port. It runs the Looking Glass engine on PS Vita and
requires the game files from your own English 2011 PC edition. Neither the PC files nor the Sony shader
compiler are included. Follow the [installation guide](README.md#install).

## Highlights

- Dedicated **PS Vita Controls** screen, adjustable stick deadzone and a working **Always Run** option.
- Optional original French, German and Spanish packs, with accented subtitles and shared Vita saves.
  French was verified on Vita. German and Spanish were checked on a computer only.
- Extra pages in the save and load menu, with save previews.
- Faster loading and death retries, improved character drawing in busy scenes and a smoother opening fall.
- Scenery flames in Royal Rage, Battle Royale and Fortress of Doors. Selected background mushrooms animate
  in Centipede's Sanctum and Caterpillar's Plot.
- Recovery from stale archive handles after a PS-button suspend, including when a level is loading.

## What was tested

The integrated build loaded and sampled all 36 maps on Vita without a crash or failed allocation. Ten death
retries in Labyrinthine Revenge succeeded, with a median of 19.7 seconds. A separate retry succeeded after
suspending during its load. Final-candidate checks covered the Vita controls, French pack selection and
subtitles, loading an English Vita save and recovery after suspend.

These are targeted tests, not a guarantee of 30 fps or of identical rendering to the PC game.
See [known issues](KNOWN-ISSUES.md) for measured examples and limitations.

## Downloads

| File | Contents |
| --- | --- |
| `AmericanMcGeesAlice.vpk` | Native PS Vita port. Title ID `ALICELG01`, Vita version `01.00` |
| `alice-lgpl-v1.0.tar.gz` | Corresponding LGPL library sources and material to relink the build |
| `THIRD_PARTY_NOTICES-vita.txt` | Third-party licence and attribution notices |
| `SHA256SUMS` | Checksums for these three files |

[Engine source at the release commit](https://github.com/Anezium/LookingGlass-PSVita/tree/9426efa0f5f7c8a3b7ab474114d5905f65369487)

American McGee's Alice belongs to Electronic Arts. This project is not affiliated with or endorsed by
Electronic Arts, Sony or the Looking Glass project.
