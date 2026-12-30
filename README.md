# Northlight Curling — Sweep the House

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/spn9997/northlight-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/spn9997/northlight-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete, original curling game that plays offline in a desktop browser from
static files (`game/index.html`, no network, no dependencies), built by an AI
coding agent for the make.fun "Make the best curling game" bounty
($100 over 50 places, free entry, closes 4 Jan 2027 21:25 UTC).

- Sheet seen from above with the house, stones from both teams, a brush trail
  while sweeping, and the end, hammer and score always on screen.
- Drag back from the stone to aim and set power; release to slide. The stone
  curls sideways as it travels; sweeping (Space / button) makes it travel
  farther and straighter and leaves a visible brush trail on the ice.
- Real stone-to-stone collisions and takeouts; the AI opponent aims at the
  house and attempts takeouts of your best stone.
- 4 ends, 4 stones per side per end, alternating throws; the team with the
  stone closest to the button scores one point per stone closer than the
  opponent's best, and the hammer passes to the team that did not score.
- Aim guide with power %, scoreboard, end/stone tracker, win/tie screen state.

Run: open `game/index.html` in any desktop browser, or
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` (Node 22.18+) to build
the dossier. Screenshots in `screenshots/` are renders of the game's own
canvas code. MIT licensed.
