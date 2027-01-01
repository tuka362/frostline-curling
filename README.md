# Frostline Curling

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/tuka362/frostline-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/tuka362/frostline-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

An original offline curling game built for the
[make.fun best curling game bounty](https://make.fun/bounty/best-curling-game-20261228-2125).
One static page, no libraries, no network requests: the aurora sheet, stones
and brush trail are drawn with Canvas 2D and every sound is synthesised with
WebAudio.

## The game

You skip the teal stones against the red CPU over **4 ends**, 4 stones a side
per end, alternating throws. Closest stone to the button scores one point for
each of your stones nearer than the CPU's best; whoever scores gives up the
**hammer** (last stone) for the next end, and a blank end keeps it.

- **Aim** with the mouse (or ↑/↓) — the dotted line previews the curl.
- **Throw**: hold the mouse to charge power, release to deliver.
- **Spin**: ←/→ chooses the curl direction; the bend grows as the stone slows.
- **Sweep**: hold Space (or the mouse) while your stone slides. The brush
  trail shines on the ice, friction drops and the stone runs longer and
  straighter.
- Real rules in play: hog line (a stone that stops short comes off), back
  line, guards, freezes and elastic takeouts with stone-on-stone collisions.
- The CPU skip reads the house: it draws to the button, throws guards, and
  calls takeouts on your best stone, at Club / Provincial / Championship
  accuracy. End, hammer, stones left and score stay on screen throughout.

## Run it

Open `game/index.html` in desktop Chrome — it plays straight from the file,
offline. Screenshot staging lives at `game/index.html?shot=cover|aim|sweep|score`.

Hand-in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies
`game/` and `screenshots/` to `out/` and writes `out/dossier.json` with
`buildDossier` from `vendor/makefun-game.ts` (the kit's copy, unchanged).

MIT licensed — see `LICENSE`.
