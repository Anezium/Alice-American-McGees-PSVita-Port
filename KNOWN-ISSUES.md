# Known issues — v1.0

## Performance

- The game does not hold 30 fps everywhere. Busy fights, effects and a few transitions can still slow it down.
  On two recorded Vita replays of the integrated release profile, 95% of sampled frames took at most **48.15 ms**
  in Skool Daze and **43.30 ms** in Pale Realm. Other scenes can run slower.
- The first launch or visit to a level can take longer while shaders are prepared. Some chapter loads take
  tens of seconds, and boss checkpoints can still cause a short pause.
- The optional 30 FPS cap is a ceiling, not a guarantee. A change to Frame Limit takes effect after
  choosing **Apply** and restarting.
- On four paired Vita tests, preparing and displaying the World Map added about 0.35–0.64 seconds to
  the overall load. Results vary by map and storage.
- Hollow Hideaway overlaps some work between frames for steadier pacing, at the cost of extra input delay.
- Internal render scale is 0.75, so the picture is softer than on PC.

## Picture

- Fine surface detail layers are disabled. Fog can look different on large surfaces near a fog-bank edge.
- Water has moving highlights but does not reflect nearby scenery. Live camera views are missing in Fortress
  of Doors and Skool's Out, and live mirrors are missing in Crazed Clockwork and Castle Keep.
- Some ropes look stiff while Alice swings. Some background objects remain static, dynamic lights do not
  light the world and particle counts are limited.

## Compatibility

- The tested game data is the English 2011 PC edition. Other editions and PlayStation TV are not verified.
- PC saves cannot be imported. Back up your Vita saves before changing builds.
- French was tested on Vita. German and Spanish were tested on a computer only. Changing language requires
  a restart. See the [installation guide](README.md#optional-languages) for pack names.
