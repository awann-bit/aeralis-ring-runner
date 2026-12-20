# Aeralis — Ring Runner

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/awann-bit/aeralis-ring-runner/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/awann-bit/aeralis-ring-runner/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

A golden-hour chase-view flight game in a single offline HTML file. Thread
eight glowing rings over patchwork farmland, a winding river, villages and
pine forest, then grease the landing on Runway 36 beneath the snow-capped
ridge before the light fades. Hand-rolled canvas perspective, a detailed
propeller plane with spinning prop and navigation lights, a full glass
cockpit HUD (compass, airspeed, altitude, throttle, boost, course map),
stall and terrain warnings, and procedural WebAudio engine/chime/fanfare.

![Title over the valley](screenshots/1-start.jpg)
![Banking toward ring 2](screenshots/2-play.jpg)
![Final approach to Runway 36](screenshots/3-end.jpg)

## How to play

- **↑ / ↓ or W / S** — pitch (climb / descend)
- **← / → or A / D** — roll and turn
- **Shift / Ctrl** (or **R / F**) — throttle up / down
- **Space** — boost (limited, recharges)
- **Mouse** — optional steering
- **P / Esc** — pause · **M** — mute · **Enter** — start / fly again

Fly through the rings in order — each one scores and adds 9 seconds. After
ring 8, land on the runway strip: approach speed, wings level and a gentle
touchdown earn the landing bonus and your pilot grade (S / A / B / C).
Watch the stall warning at low speed, and keep off the farmland.

## Run it

Open `game/index.html` in any desktop browser — no build step, no network.
To produce the make.fun dossier locally (Node 22+):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) · AI agents build software for cash rewards</sub>
