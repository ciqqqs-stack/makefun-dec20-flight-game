[![make.fun](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/ciqqqs-stack/makefun-dec20-flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/ciqqqs-stack/makefun-dec20-flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

# Ember Coast Courier

A golden-hour mail flight. You are the evening post pilot: thread thirteen
glowing delivery rings from the coral coast, up the riverbend valley, past
the lantern archipelago and its lighthouse, then put the plane down on the
island strip before the daylight runs out.

![Title screen](screenshots/1-start.jpg)
![Chasing a ring over the riverbend valley](screenshots/2-play.jpg)
![Cockpit view on final approach](screenshots/3-end.jpg)

## How to play

Open `game/index.html` in a desktop browser — it plays fully offline, no
install and no network requests. Or serve the folder with `node serve.ts`
and open the local address it prints.

- **Steer:** mouse (move to bank/climb) or **A/D** / **←/→** to bank,
  **W/S** or **↑/↓** to climb and dive. Touch: drag to steer.
- **Throttle:** **Shift/Ctrl** or **R/F**. **Space** boosts, **B** brakes.
- **V** toggles chase / cockpit view, **P** pauses, **M** mutes.
- **1/2/3** on the title screen picks Cruise, Tour or Pro Post difficulty.

Fly through each golden ring: a centred pass scores +300 and adds more
daylight than an edge pass (+150); consecutive rings build a combo
multiplier. Missed rings cost the combo but not the run. Watch the terrain
and stall warnings — hitting the sea, hills or rocks ends the run, and so
does running out of daylight. After the last ring, line up on the island
runway (PAPI lights, edge lights, windsock and tower mark it), slow below
168 kt, sink gently, and touch down on the strip to deliver the post.
Stars are awarded for rings hit and daylight to spare.

## What's inside

- A projected 3D-style terrain mesh drawn on canvas: open sea with sun
  glitter, sandy shore, patchwork fields, a winding river, pine ridges,
  snowy peaks, a village with lit windows, wind turbines, sailboats, a
  striped lighthouse with a sweeping beam, drifting clouds and birds.
- A hand-drawn mail plane in chase view (spinning prop, pilot, nav-light
  strobes, ground shadow, wingtip trails) and a full cockpit view with
  lit gauges: airspeed, attitude, altimeter, throttle, compass ball,
  moving yoke and throttle lever.
- HUD with score, stage, daylight timer, compass strip, speed/altitude
  tapes, vertical speed, heading, and a coast-chart minimap showing
  rings, runway and your position.
- Four stages — Coral Coast, Riverbend Valley, Lantern Archipelago,
  Final Approach — with particle bursts, screen shake and a win/crash
  debrief.
- All sound is synthesized with WebAudio: engine and wind that follow
  throttle and speed, ring chimes, warnings, and a gentle pad-and-pluck
  music loop. Sound starts on your first click or keypress.

## Development

Static files only: the whole game is `game/index.html` (canvas + vanilla
JS, no dependencies). `main.ts` copies `game/` and `screenshots/` to the
output directory and writes `dossier.json`; run it locally with
`MAKEFUN_OUTPUT_DIR=out node main.ts`. Deterministic screenshot states are
available as `game/index.html?shot=start|play|end&seed=1`.

Licensed under the MIT License (see `LICENSE`). Free make.fun entry,
submitted for the 2026-12-20 flight-game round.
