# WOD Clock

A CrossFit-style LED gym clock for iPad that works offline.

## Make it work offline on your iPad (one-time setup)
1. Create a new GitHub repository, e.g. `wod-clock`, and upload all files in this folder.
2. In the repo: Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
3. Open `https://<your-username>.github.io/wod-clock/` in Safari on the iPad (with internet, once).
4. Tap Share > Add to Home Screen.
5. From now on, open it from the Home Screen icon. It runs full screen and works with no internet.

Tip: Settings > Display & Brightness > Auto-Lock > Never keeps the screen on during long workouts.

## Modes
- CLOCK: time of day (24 h)
- FOR TIME: counts up, optional time cap, manual round counter
- AMRAP: counts down, manual round counter
- EMOM: every X minutes for N rounds
- INTERVALS: work/rest x rounds (Tabata 20/10 x 8 by default; rest shows in green)

Countdown before start: off / 3 s / 10 s. Beeps at 3-2-1, long beep on GO, double beep on rest, buzzer at the end.
