# Offline Execution and Performance

**Example pattern:** a game that runs with zero network requests from
a double-clicked local file, at 60 fps on one canvas.

## Pattern

- **No external assets, by construction:** no `<img>`, no webfonts, no audio files, no
  `fetch`, no CDN links. The only "network" surface is the HTML file itself. Verify by
  grepping the sources for `http` — `main.ts` does this as a validation check
  (`hasNoExternalAssets`).
- **Precompute, don't recompute:** skyline buildings + lit windows generated once at
  load; rain is a fixed 130-drop pool, recycled. Per-frame work is draws and arithmetic
  only — no allocations in the hot path except the bounded 14-point ball trail.
- **One canvas, one context:** a single 960×600 2D context. No layers, no offscreen
  canvases, no DOM per entity. The whole frame is a few dozen draw calls.
- **`requestAnimationFrame` with clamped `dt`:** `dt = min(0.05, …)`. A backgrounded tab
  or a slow frame can't inject a giant step that teleports the ball through a wall.
- **Fast-forward is a multiplier, not a hack:** `timeScale` (×4, key `F`) multiplies `dt`
  in the loop, so clock, AI, ball, and rain all accelerate consistently — useful for
  reaching the final whistle in tests.

## Pitfalls

- **`Math.random()` in draw is a performance *and* correctness bug:** it re-rolls every
  frame (shimmer) and costs a call per window per frame. Generate once.
- **`shadowBlur` is the most expensive call in the file:** used for neon lines, goal
  frames, and the ball glow — a handful of uses is fine; applying it to every rain
  drop or window would tank the frame rate. Keep it on few, large elements.
- **Don't trust "it runs on my machine":** the test asserts a non-blank canvas and zero
  console errors in the sandboxed headless browser — the same constrained environment
  the game will be judged in.

## Code pointers

- `game.js` — `seedSkyline()`, `drops` pool, `loop()` (`dt` clamp, `timeScale`).
- `main.ts` — `hasNoExternalAssets` check.
