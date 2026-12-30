# House Call — Curling

[![Bounty](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![Rank](https://make.fun/badge/estrada6189/curling-game/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![Reward](https://make.fun/badge/estrada6189/curling-game/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

A complete top-down curling game in one self-contained HTML file — no
libraries, no network, plays offline in desktop Chrome. You (red) face the
house skip (yellow) over **4 ends, 6 stones a side**, with real curling
scoring: closest stone to the button scores, the hammer throws last and
passes to the team that didn't score, hogged stones are removed.

![Sweeping a draw into the house](screenshots/1-play.jpg)

## How to play

Open `game/index.html` in a browser (or run the hand-in program below and
open `out/game/index.html`).

- **Aim** — mouse, or `↑` / `↓`. A dotted preview shows the draw and its curl.
- **Curl** — `A` / `D` (or `←` / `→`) picks out-turn ↶ or in-turn ↷; the
  stone bends that way as it slows, like real ice.
- **Throw** — hold mouse or `SPACE` to charge the power meter, release to
  deliver. Draw weight is ≈46% (marked on the meter); guards sit lower,
  takeouts higher.
- **Sweep** — hold mouse or `S` while your stone slides. The brush polishes
  the ice ahead of the stone (watch the swept trail), so it carries farther
  and curls less. Release to let it bend.
- `P` pause · `M` sound · `R` restart.

## Features

- Full match flow: title/help overlay, alternating throws against an AI skip
  that draws, guards, and calls takeouts, end scoring, hammer rotation,
  final result and play-again.
- Stone physics: friction, speed-dependent curl, sweeping that changes both,
  elastic stone-on-stone collisions, hog-line and out-of-play removal.
- The sheet from above: pebbled ice, house rings, hog/back/tee lines, hack,
  side boards and crowd — plus a live scoreboard (end, hammer, per-end
  score, stones remaining) and a power meter with weight zones.
- Tiny WebAudio stone clacks, no audio assets. Keyboard and mouse throughout.
- Deterministic screenshot hooks: `game/index.html?shot=play|aim|title|score`
  stages the scenes in `screenshots/` (real renders of the game's own code).

## Hand-in program

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to `MAKEFUN_OUTPUT_DIR` (default `/output`) and writes
`dossier.json` with the vendored make.fun library:

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```
