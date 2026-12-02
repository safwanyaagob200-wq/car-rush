# Car Rush — PC Edition

[![make.fun bounty](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/bounty/best-racing-game-20261202-2000)
[![rank](https://make.fun/badge/best-racing-game-20261202-2000/safwanyaagob200-wq/car-rush/rank.svg)](https://make.fun/bounty/best-racing-game-20261202-2000)
[![reward](https://make.fun/badge/best-racing-game-20261202-2000/safwanyaagob200-wq/car-rush/reward.svg)](https://make.fun/bounty/best-racing-game-20261202-2000)

An entry to the make.fun bounty
[Make the best racing game](https://make.fun/bounty/best-racing-game-20261202-2000):
a complete 3-lane highway racer in a single HTML file — dodge traffic, grab
coins, burn nitro and race 3000 metres down to a checkered finish line.

## The game

You drive a red sports car down a three-lane highway. Traffic streams in
from the top; coins are worth +50, a near miss is worth +20, and nitro (Space)
pushes you past the top speed. The race is 3000 m long, split into 3 stages
of 1000 m, with roadside distance boards counting down and a checkered
finish line at the end. You have 3 lives — a crash costs one and gives you
1.5 seconds of flashing invincibility. Speed rises every 15 seconds, so the
road keeps getting busier.

- **Controls** — Arrows / WASD to steer, accelerate and brake · Space = Nitro
  · P = Pause · M = Mute · Enter = Start / Restart. Mouse: click the START,
  RESUME, PLAY AGAIN and HUD buttons. Touch: hold the left or right side of
  the screen to steer, tap the on-screen buttons.
- **Screens** — title, 3-2-1-GO countdown, racing HUD (score, speed, coins,
  lives, stage, distance left with a progress bar), pause overlay, FINISH
  screen (final score, time, coins, best score, +500 finish bonus) and GAME
  OVER screen (final score, distance reached, best score).
- **Sound** — engine hum tied to speed plus coin, near-miss, crash, stage and
  finish sounds, all synthesized with the Web Audio API. M mutes.
- **Best score** is saved in localStorage.

## Running

No build step — open `game/index.html` in a desktop browser, or serve it:

```
node serve.ts
```

then open http://localhost:8080. `main.ts` is the make.fun hand-in program
(it copies `game/` and `screenshots/` to the output directory and writes
`dossier.json`):

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Files

- `game/index.html` — the whole game: page, CSS, canvas rendering and inline
  JavaScript. No external libraries, no external images, no network requests.
- `screenshots/` — 1-start.jpg, 2-action.jpg, 3-nitro.jpg, 4-finish.jpg,
  real renders of the game (see `shots.json` for the staged scenes).
- `vendor/makefun-game.ts` — the make.fun dossier library, copied unchanged
  from the competition kit.
- `serve.ts` — a tiny dev-only static server for `game/`.
- `main.ts` — the hand-in program for the make.fun harness.
