# Turbo Sprout Grand Prix

![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)
![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/xyg-lgtm/make-fun-kart-racer/rank.svg)
![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/xyg-lgtm/make-fun-kart-racer/reward.svg)

Turbo Sprout Grand Prix is an original garden-themed kart racer entered in the [Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600) contest.

Race 3 laps on Garden Circuit in a field of 8 racers, including you and 7 AI rivals. Drift through corners to earn a boost and use 5 items to take the lead — Turbo Pepper, Bubble Shield, Banana Peel, Homing Tomato, and Golden Carrot.

Track your rivals on the minimap and check your place, lap, time, and speed on the HUD. The game includes a title screen, race countdown, pause menu, finish standings, and synthesized sound.

## Controls

- **WASD or arrow keys** — Accelerate, brake, and steer
- **Shift** — Drift
- **Space or E** — Use an item
- **P** — Pause or resume
- **R** — Restart
- **M** — Mute or unmute
- **Mouse** — Hold to accelerate and drag to steer. Click buttons or the item icon to use your item.

## Run

Open `game/index.html` in desktop Chrome. No build or network connection is required.

To serve the game statically, run `python3 -m http.server` from the project root and open [`/game/`](http://localhost:8000/game/).

Append one of these query strings to the game URL for a screenshot.

- Title screen — `?shot=start&seed=1`
- Race — `?shot=play&seed=1`
- Finish standings — `?shot=end&seed=1`

Build the dossier with Node 22 by running `MAKEFUN_OUTPUT_DIR=/tmp/kart-out node main.ts`.

## License

MIT

Grass slows you down, so the fastest line stays on the asphalt and uses drift boosts out of the tightest corners.

Item boxes respawn after a few seconds, so a rival right behind you can still grab a surprise of their own.

Best-lap timing and the live minimap make every one of the three laps easy to follow from lights to checker flag.
