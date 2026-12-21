# Browser Game Architecture

**Example pattern:** a single-file game (`game/game.js`, ~700 lines)
driving one `<canvas>` with a `requestAnimationFrame` loop, a small state machine, and a
`window.__game` debug/test surface.

## Pattern

- **One loop, two phases:** `update(dt)` mutates state, `draw()` renders it. Never draw
  inside update, never mutate inside draw. `dt` is clamped (`min(0.05, …)`) so a tab
  switch can't teleport the ball.
- **State machine:** `kickoff → play → goal → kickoff … → end`. Each state has a timer
  (`stateT`); transitions are the only place score/clock/banner change. This made the
  test deterministic: staging a state is one assignment.
- **Single source of truth:** `ball`, `players[]`, `score`, `clock`, `heat` are plain
  objects at module scope. Rendering reads them; nothing is cached in the DOM.
- **Tunable constants up top:** `PAL` (palette), `COURT`, `GOAL`, `MATCH_LEN`. Art
  direction is a config change, not surgery — a "build for iteration" rule.

## Pitfalls

- **Don't let AI and input fight:** exactly one player is human-controlled (`active`);
  every other player runs `aiMove`. The auto-switch only fires when another cyan player
  is clearly nearer the ball (`bd < dist(active, ball) - 40`) — without the hysteresis
  the ring flickers between players every frame.
- **Expose a test surface early:** `window.__game` (getters + `setBall/setScore/setClock/
  startPlay/shoot/reset`) is how the Playwright test stages every screenshot. Without
  it, staging a goal or a final whistle means playing the game in real time.
- **Keep the loop cheap:** one canvas, no per-frame allocations in the hot path except
  the ball trail (bounded to 14 points).

## Code pointers

- Loop + states: `game.js` — `loop()`, `update()`, `onGoal()`.
- Test surface: `game.js` — bottom, `window.__game`.
