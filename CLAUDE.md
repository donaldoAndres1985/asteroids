# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Clone of the arcade classic **Asteroids**, implemented in pure HTML5 canvas with vanilla ES6+ JavaScript. No framework, no bundler, no dependencies, no package.json — the entire game logic lives in a single file, `game.js`, loaded directly by `index.html`.

## Running the game

Open `index.html` directly in a browser, or serve it locally:

```bash
npx serve .
```

Then visit `http://localhost:3000`.

There is no build step, linter, or test suite in this repo — changes to `game.js` take effect on browser reload.

## Architecture

Everything is in `game.js`, organized top-to-bottom as:

- **Input** — two globals, `keys` (currently-held) and `justPressed` (edge-triggered, consumed via `pressed(code)`), populated by `keydown`/`keyup` listeners.
- **Entity classes** — `Bullet`, `Asteroid`, `Ship`, `Particle`. Each has its own `update(dt)` and `draw()`; there is no shared base class or entity-component system.
- **Global mutable state** — `ship`, `bullets`, `asteroids`, `particles` arrays plus `score`, `lives`, `level`, `state` live as module-level `let` bindings, reset by `initGame()` and advanced by `nextLevel()`.
- **Game loop** — `requestAnimationFrame(loop)` drives `update(dt)` then `draw()` each frame; `dt` is delta-time in seconds, clamped to 0.05s to avoid huge steps after tab-switch.
- **Collision/cleanup pattern**: entities carry a `dead` flag set during update/collision checks, then arrays are rebuilt each frame via `.filter(e => !e.dead)`. New entities produced mid-frame (e.g. asteroid split fragments, bullets fired) are pushed into a local array and concatenated in afterward — see the bullet-vs-asteroid loop in `update()`.
- **Toroidal space**: all positions wrap via the `wrap(v, max)` utility — ships, asteroids, and bullets that exit one edge reappear on the opposite side.
- **State machine**: `state` is one of `'playing' | 'dead' | 'gameover'`, checked at the top of `update()` to branch behavior (e.g. `'dead'` runs a respawn timer, `'gameover'` waits for Space to call `initGame()` again).
- **Asteroid sizing**: size 3 (large) → 2 (medium) → 1 (small), each with its own radius/speed/score in the parallel `RADII`/`SPEEDS`/`POINTS` arrays indexed by size. `Asteroid.split()` produces two smaller asteroids at the same position; size-1 asteroids don't split further.

Canvas dimensions are fixed constants `W = 800`, `H = 600` matching the `<canvas>` element in `index.html`.
