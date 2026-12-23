# Turbo Tiki Kart — Sunset Bay Grand Prix

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/dickiyudi/turbo-tiki-kart-20261223/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/dickiyudi/turbo-tiki-kart-20261223/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

An original pseudo-3D kart racer that plays offline in desktop Chrome from
static files. Eight karts on the grid, a sunset island circuit with hills and
banked-feel curves, item boxes, drift boost, lap counter and a finish you can
cross first.

## How to play

Open `game/index.html` in a desktop browser (or serve this folder with any
static server). No network requests, no assets — every sprite is canvas shapes
and every sound is procedural WebAudio.

- **↑ / W** drive, **↓ / S** brake, **← → / A D** steer
- **SHIFT + steer** drift; release for a drift boost
- **SPACE / E** use item: 🌶 chili boost, 🫧 bubble shield, 🛢 oil slick
- **P** pause, **M** mute; mouse hold also accelerates, click starts

Race 7 named rivals (Pina, Koko, Mango, Lilo, Bobo, Taro, Suki) over 3 laps.
Rubber-band AI, spin-outs on contact, off-road slowdown, position/lap/time HUD,
progress bar with every kart, speedometer, item slot and drift meter.

## Entry layout

- `main.ts` — Node 22 program: copies `game/` + `screenshots/` to `/output`
  and writes `dossier.json` via the vendored library
  (`MAKEFUN_OUTPUT_DIR=out node main.ts` locally)
- `vendor/makefun-game.ts` — copied from the official kit, unchanged
- `game/index.html` — the whole game, one static file
- `screenshots/` — real renders of the game in Chrome

MIT licensed. Original art, names, track and sounds.
