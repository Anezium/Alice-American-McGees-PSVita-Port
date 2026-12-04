# Known limitations and ongoing work — v1.0

## What to expect in v1.0

- **Performance varies by scene.** Busy fights and effects can drop below 30 FPS. In Vita replay tests on a pre-release build, 95% of frames in the measured windows took at most **48.15 ms** in Skool Daze and **43.30 ms** in Pale Realm. These were two samples with a comparison profile before the final Frame Limit and World Map changes. They are not average FPS or measurements of the final VPK.
- **Loading and brief pauses.** First visits can take longer while shaders are prepared. Some chapter loads take tens of seconds, and boss checkpoints can still cause a short pause. The World Map added about 0.35–0.64 seconds in four paired load tests on Vita. Hollow Hideaway trades some input responsiveness for steadier frame pacing.
- **Frame limit.** The optional 30 FPS cap is a ceiling. It does not speed up a slow scene. Select **Apply** and restart after changing it.
- **Rendering differs from PC.** The 3D world is rendered internally at 75% of screen resolution. Fine detail layers are disabled, fog can differ at large surface edges, and dynamic lights do not light the world geometry. Water highlights move, but water does not reflect surrounding scenery. Live in-world camera feeds and mirrors are disabled. The swinging rope animation is simplified, particle counts are capped, and most non-sky background animations remain static.
- **Game data and saves.** The English 2011 PC data set is the tested base. Other editions and PlayStation TV have not been verified. Original PC saves cannot be imported. Back up your Vita saves before changing builds.
- **Languages.** French was tested on Vita. German and Spanish packs were tested on a computer only. Changing packs in Game Options requires a restart. See the [installation guide](README.md#optional-languages).

## What we're working on

- **Frame pacing in busy fights** without lowering the current render scale. We're using repeatable Vita replays to check changes in Skool Daze and Pale Realm. An experimental change to reuse per-frame buffers has only partial Vita timing coverage and is not included in v1.0.
- **Load and checkpoint pauses.** We're testing more ways to shorten level setup without increasing peak memory. The latest loading prototype was tested on a computer only and is not included in v1.0.
- **Visual parity and scene-specific reports.** Rope motion, fog edges, and linked views are candidates for targeted fixes. Earlier reports of smoke drawing through a wall and of a player-camera angle in Fortress of Doors 2 have not been verified on the final build. Neither report is a confirmed v1.0 defect.
- **More real-hardware coverage.** The exact final executable was tested uncapped on a prepared Vita. A fresh VitaShell installation, a 30 FPS retest on the final executable, an attended play and audio check (including both story films), and German and Spanish pack checks on Vita remain unverified.

If you report an issue, include the chapter or room, what you did just before it, your game language, whether the 30 FPS cap was on, and your Vita model if known. A short clip helps more than an FPS number on its own. Please do not attach game files.
