# Coral Kingdom — Spot the Difference

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Samot72/best-spot-the-difference-game-20261215-0400-entry-r2/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Samot72/best-spot-the-difference-game-20261215-0400-entry-r2/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

Two reefs, side by side. Almost the same. **Coral Kingdom** is a
spot-the-difference dive across three hand-painted (procedural canvas)
underwater scenes — a sunlit coral kingdom, a glowing jellyfish grotto,
and a turtle cove at dusk — with 8, then 9, then 10 quiet changes hidden
in each pair: a star blooming on a turtle's shell, a treasure chest
creaking open, a clam revealing its pearl, an octopus blowing a bubble
ring…

## How to play

- Click a difference in **either** reef. A hit rings it in green on both
  twins, ticks the big **differences-left counter** down, and names what
  changed.
- A wrong click costs **5 seconds** and breaks your combo — look twice,
  tap once.
- Combos pay: consecutive finds score 100, 125, 150… and leftover time
  becomes a bonus at the end of each reef.
- Stuck? Press **H** for a hint pulse (−150 points, limited per reef).
- Keyboard: arrow keys move the magnifier, **Tab** switches reef,
  **Enter** marks the spot, **N** next reef, **R** restart, **M** mutes
  the WebAudio chimes.
- Run out of time and the surviving secrets are revealed in amber so you
  can study them before diving again.

Every reef is drawn by the same painter code for both panels; the
right-hand twin applies a handful of honest changes. No images, no
network, no build step — one HTML file paints turtles, jellyfish,
anemones, fan corals and treasure with canvas paths.

## Run it

Static files, no build step, no network: serve `game/` with any static
server, or from this repo:

```sh
node serve.ts        # then open http://localhost:8080
```

Hand-in (copies `game/` + `screenshots/` and writes `dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Layout

- `game/index.html` — the whole game: painter, rules, HUD, sound
- `main.ts` — hand-in program (Node 22)
- `serve.ts` — tiny static server for local play
- `screenshots/` — real renders of the game (`?shot=reef|grotto|cove|clear&seed=1`)
- `vendor/makefun-game.ts` — kit dossier builder, unchanged

## License

MIT — see `LICENSE`.
