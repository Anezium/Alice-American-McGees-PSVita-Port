# Known limitations and ongoing work — v1.0

## What to expect in v1.0

- **Performance varies by scene.** Busy fights and effects can drop below 30 FPS. On two Vita tests of the integrated release profile, 95% of the sampled frames took at most **48.15 ms** in Skool Daze and **43.30 ms** in Pale Realm. These are two gameplay samples, not average FPS or a guarantee for the rest of the game.
- **Loading and brief pauses.** First visits can take longer while shaders are prepared. Some chapter loads take tens of seconds, and boss checkpoints can still cause a short pause. The World Map added about 0.35–0.64 seconds in four paired load tests on Vita. Hollow Hideaway trades some input responsiveness for steadier frame pacing.
- **Frame limit.** The optional 30 FPS cap is a ceiling. It does not speed up a slow scene. Select **Apply** and restart after changing it.
- **Rendering differs from PC.** The 3D world is rendered internally at 75% of screen resolution. Fine detail layers are disabled, fog can differ at large surface edges, and dynamic lights do not light the world geometry. Water highlights move, but water does not reflect surrounding scenery. Some in-world camera feeds and mirrors are not rendered live. Rope visuals, particle counts, and some background animation are simplified.
- **Game data and saves.** The English 2011 PC data set is the tested base. Other editions and PlayStation TV have not been verified. Original PC saves cannot be imported. Back up your Vita saves before changing builds.
- **Languages.** French was tested on Vita. German and Spanish packs were tested on a computer only. Changing packs in Game Options requires a restart. See the [installation guide](README.md#optional-languages).

## What we're working on

- **Frame pacing in busy fights** without lowering the current render scale. We're using repeatable Vita replays in areas such as Skool Daze and Pale Realm to separate real improvements from run-to-run variation.
- **Load and checkpoint pauses.** We're testing more ways to reduce level setup time and its memory peak. The next loading changes and scratch-buffer experiments are not enabled in v1.0 and still need full Vita qualification.
- **Visual parity and scene-specific reports.** Rope motion, fog edges, and linked views are candidates for targeted fixes. We're still trying to reproduce an earlier report of smoke drawing through a wall and a separate player-camera angle report in Fortress of Doors 2 on the final build. Neither report is a confirmed v1.0 defect.
- **More real-hardware coverage.** The exact final executable was tested on a prepared Vita. A fresh VitaShell installation, an attended check of both story films with sound, and German and Spanish pack checks on Vita are not part of this qualification.

If you report an issue, include the chapter or room, what you did just before it, your game language, whether the 30 FPS cap was on, and your Vita model if known. A short clip helps more than an FPS number on its own. Please do not attach game files.
