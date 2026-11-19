# American McGee's Alice for PS Vita, version 1.0

First public release of the unofficial native port. It runs the Looking Glass engine, rebuilt for the Vita.
You need your own copy of the 2011 PC game files; none are included.

## Install

Follow [README.md](README.md). If you installed an earlier test build, delete its bubble first and remove an old
`ux0:data/alice/private/vita_renderer.json`, as the README explains.

## What to expect

- Most of the game runs at 20 fps or more while you play, at 0.75 render scale. 30 fps is the goal for later
  versions.
- The original skies are back and move.
- Fog is back on walls and floors, as on PC (the Vale of Tears is the clearest case). On the Vita it is worked out
  at the corners of each surface rather than for every pixel, so a large wall at the edge of a fog bank can look a
  little lighter or darker than on PC.
- Three places still drop below 20 fps: the Jabberwock fight, the chess board fights and the busiest part of
  `skool1`. See [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

## Files

| File | What it is |
|---|---|
| `AmericanMcGeesAlice.vpk` | the game, install with VitaShell |
| `alice-lgpl-rc23.tar.gz` | LGPL sources and object files to relink the game |
| `THIRD_PARTY_NOTICES-vita.txt` | licences of every library linked into the game |
| `SHA256SUMS` | checksums of the files above |

Engine source: tag `vita-v1.0.0` on [Anezium/LookingGlass-PSVita](https://github.com/Anezium/LookingGlass-PSVita).

American McGee's Alice belongs to Electronic Arts. This project is not affiliated with or endorsed by Electronic
Arts, Sony or the Looking Glass project.
