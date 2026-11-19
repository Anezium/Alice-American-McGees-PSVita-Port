# Known issues

This list covers version 1.0. Frame times were measured on a PS Vita at 0.75 render scale. "p95" means 95% of
frames are faster than the given time; 50 ms is 20 fps.

## Performance

- Most of the game stays at or above 20 fps while you play. The goal of 30 fps is not reached yet.
- Three places still drop below 20 fps for long stretches (map file names):

  | Map | Where | Measured p95 |
  |---|---|---:|
  | `jlair2` | the Jabberwock fight, worst during its fire breath | about 63 to 65 ms |
  | `wchess1` | the chess board fights | about 53 to 63 ms |
  | `skool1` | the busiest part of the map | about 51 ms |

- When a boss fight starts (the Mad Hatter, the Jabberwock), the game freezes for about half a second while it
  saves its checkpoint.
- Coverage: nine maps were measured while playing, through fights or a recorded route. The other maps were
  measured standing at their entrance only, so a heavy scene deeper in one of them can be slower than this list says.
- The render scale is 0.75 to keep the frame rate up, so the picture is softer than on PC.

## Picture

- Skies use the original sky art and move, but a few sky effects are missing: animated sprite deforms, wave
  ripples on sky surfaces, and the sky fade in `fortress1`.
- Water does not move and has no reflections.
- Fog on walls and floors is worked out at the corners of each surface, not for every pixel. Large surfaces that
  cross the edge of a fog bank can look lighter or darker than on PC, for example some walls in `fortress1`.
- In some places, scenery or smoke can show through walls.
- The Fortress of Doors 2 camera has a reported problem that is still under investigation.

## Other

- The first launch, and the first visit to a map, can take longer while shaders compile.
- Saves from the PC version cannot be loaded.
- Only the English 2011 PC files were tested.
