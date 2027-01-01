# Frostline Curling

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/tuka362/frostline-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/tuka362/frostline-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

An original offline curling game built for the
[make.fun best curling game bounty](https://make.fun/bounty/best-curling-game-20261228-2125).

Open `game/index.html` in desktop Chrome — no network, no dependencies.
Drag to aim and set power, ←/→ for curl spin, hold SPACE while your stone
slides to sweep (brush trail, less friction, straighter line).
Four ends, four stones each per end against a CPU that draws to the house
and takes out your best stone; hammer and score stay on screen.

Hand-in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies
`game/` and `screenshots/` to `out/` and writes `out/dossier.json`.
