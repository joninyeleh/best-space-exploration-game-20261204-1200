# Voidcartographer — The Amber Drift

[![best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/joninyeleh/best-space-exploration-game-20261204-1200/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/joninyeleh/best-space-exploration-game-20261204-1200/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)

An original space-exploration game for desktop Chrome (keyboard + mouse),
built for the [make.fun](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
"best space exploration game" bounty. One static page, no build step, no
network requests — open `game/index.html` or serve it locally:

```
node serve.ts        # then open http://localhost:8080
```

## The voyage

You are the cartographer of the survey ship **Pale Meridian**, sent into the
uncharted Amber Drift. Every run generates a fresh star system: a named star,
seven orbiting worlds (lush, desert, ocean, ice, volcanic, crystal, and a
ringed gas giant), a comet, asteroid fields, amber anomalies, and a derelict
with a story to tell.

Your charter:

1. **Chart all seven worlds** — fly close and scan each planet (E).
2. **Recover the three Amber Keys** — deep scans mark the worlds whose ruins
   hide a Key. Land (L), drive the rover *Pebble* across the surface, commune
   with the ruin (E), and bring the Key back.
3. **Come home** — dock at Kestrel Station (F) with the finished chart.

Run out of fuel in the black, or let the hull break, and the Drift keeps its
secret.

## How to play

| Input | Action |
|---|---|
| W A S D / arrows | Fly the ship · drive the rover |
| Mouse click | Set a nav point (click a planet/station/anomaly to fly to it) |
| SHIFT / SPACE | Boost / brake |
| E | Scan · mine asteroids · probe anomalies · board the derelict · claim a Key |
| L | Land on a scanned world / launch from the surface |
| F | Dock at Kestrel Station |
| Mouse wheel | Zoom the system view |
| H / P / M | Help · pause · mute |

## Features

- **Procedural star system** — seeded generation of planet types, names,
  orbits, ruins, anomalies and hazards; press R on the title screen (or pass
  `?seed=12345`) for a new system.
- **Two ways to explore** — free-flight navigation with autopilot nav points,
  plus top-down rover expeditions on every solid world, each with its own
  terrain, hazards (lava, thin ice, spore clouds…), resource nodes and
  off-screen objective markers.
- **Resources that matter** — fuel, hull, alloys and data. Mine gold-flecked
  asteroids, harvest the comet's tail, gather alloy crystals / fuel vents /
  data spires on foot.
- **A living log** — every discovery, warning and Key is written into the
  discovery log beside a live system minimap.
- **Events with choices** — amber rifts, a derelict's last logs, distress
  pings, solar flares you can weather in a planet's shadow.
- **Upgrades** — refuel, repair and fit five ship upgrades at Kestrel Station
  (ion engine, deep tanks, long-eye scanner, amber plating, survey hold).
- **Synthesized sound** — WebAudio ambient pad, engine rumble and chimes; no
  audio files. M mutes.
- **Win, lose, score** — finish the charter for a scored victory screen, or
  retry the same system / chart a new one.

## Layout

- `game/index.html` — the whole game (canvas 2D, vanilla JS, offline).
- `screenshots/` — real renders of the game (`?shot=system|surface|dock|event`).
- `main.ts` — hands the entry in (copies `game/` + `screenshots/` to
  `/output`, writes `dossier.json` via `vendor/makefun-game.ts`).
- `serve.ts` — tiny local static server for `game/`.

## License

MIT — see [LICENSE](LICENSE).
