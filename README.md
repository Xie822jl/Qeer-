# Sunset Sprint Karts

An original top-down kart racer built for the make.fun "Make the best kart racer game" bounty.

## Play
Open `game/index.html` in a desktop browser (no network, no build step), or serve the folder:
`python3 -m http.server` then visit `/game/`.

- **Drive:** WASD or Arrow Keys
- **Use item:** SPACE (or click)
- **Pause:** P · **Mute:** M · **Start / restart:** ENTER or click

8 karts on a starting grid, 3 laps around a sunset park circuit, 7 AI rivals,
item boxes on the racing line (Rocket Soda boost, Slip Peel hazard, Bubble Shield,
Turbo Berry), live standings, lap counter, minimap, speedometer, countdown start
and a full results screen. Grass slows you down — stay on the asphalt.

## Entry layout
- `main.ts` — Node 22 entry point; copies `game/` and `screenshots/` to `/output`
  (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via `vendor/makefun-game.ts`.
- `game/index.html` — the whole game, single file, zero network requests.
- `screenshots/` — 4 real renders (1280×720): title/grid, racing with boost,
  item pickup with shield, victory results.
- `vendor/makefun-game.ts` — copied unchanged from the competition kit.

Run locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

## License
MIT — see LICENSE.
