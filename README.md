# 夜市找不同 — Night Market Spot the Difference

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Oscar7769/night-market-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Oscar7769/night-market-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

An original spot-the-difference game for the make.fun bounty
"Make the best spot the difference game".

Two near-identical Taiwan night-market scenes (hand-drawn inline SVG) sit
side by side with 8 differences: moon shape, stall sign text, lantern colour,
window light, a cat by the stall, scooter colour, potted flowers, and a
missing star. Click either panel to mark a find — a green ring appears on
both panels, the remaining counter drops, misses cost +5 seconds, a hint
costs +10 seconds, and restart reshuffles the clock.

## Play

Open `game/index.html` in a desktop browser. It runs offline from its own
files with no network request and no dependencies.

## Entry layout

- `main.ts` — Node 22 program that copies `game/` and `screenshots/` to
  `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via
  `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — copied unchanged from the official kit.
- `game/index.html` — the playable game (single static file).
- `screenshots/` — real renders of the game in a browser.

## License

MIT (see LICENSE).
