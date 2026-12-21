# Canvas 2D Procedural Assets

**Example pattern:** every visual is drawn in code — skyline, court,
goals, players, ball, rain, floodlights. Zero image/font/audio files, zero network.

## Pattern

- **Seeded generation, once:** the skyline is built once at load from a fixed-seed
  pseudo-random generator (`seedSkyline`, seed 12345). Same skyline every run, no
  flicker, no per-frame cost. Lit windows are precomputed coordinate lists.
- **Layer order = depth:** sky → skyline → court slab → court → goals → reflections →
  players → ball → rain → HUD. Reflections are drawn *before* the object they mirror.
- **Glow cheaply:** `shadowBlur` for neon lines, radial gradients for floodlight glare
  and the ball halo. A handful of gradients per frame is fine; hundreds is not.
- **Reflections without a second render:** an ellipse under the object at ~18% alpha,
  squashed vertically (`drawReflection`). Reads as wet floor for ~3 lines of code.
- **Wet sheen:** 5 diagonal translucent bands across the court, plus a vertical
  gradient on the court fill. Cheap, and it sells "rain-slicked" in a still image.

## Pitfalls

- **Don't call `Math.random()` inside draw:** the skyline windows would shimmer every
  frame. Generate once, store, draw from the store. (Rain is the exception — it is
  *supposed* to move — and even there the drops are a fixed pool, recycled.)
- **Reset canvas state:** `shadowBlur`, `globalAlpha`, `setLineDash` leak into the next
  draw call. Save/restore around effects, or explicitly reset after.
- **Contrast first:** night scenes go muddy fast. The ball is near-white-yellow with a
  glow, kits are saturated cyan/magenta, lines are neon — all against a dark court.

## Code pointers

- Skyline: `game.js` — `seedSkyline()`, `drawSkyline()`.
- Court/glare/sheen: `game.js` — `drawCourt()`. Reflections: `drawReflection()`.
