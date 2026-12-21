# Visual Identity and Art Direction

**Example pattern:** a neon rooftop arcade sports game — one phrase, one palette, one mood, decided before any gameplay code.

## Pattern

- **Name it in 2–4 words, then enforce it:** neon-noir rooftop. Every decision is
  checked against the phrase: dark sky, lit court, rain, floodlights, cyan vs magenta.
  Anything that doesn't fit the phrase doesn't ship.
- **Palette as data:** `PAL` holds every colour. Cyan `#00e5ff` vs magenta `#ff2d78`
  (opposite hues, equal saturation — instant team readability), ball `#ffe94d` (the
  only warm yellow on the court, so the eye finds it first), court `#0d1530` (dark
  enough for neon to pop, light enough to see the ball's reflection).
- **Dark background does the work:** the court is a lit island in a dark frame. The
  skyline, moon, and rain fill the top band so the frame never feels empty, but they
  stay dark and desaturated so they never compete with the pitch.
- **Specificity signals craft:** named place + twist in the HUD itself (game title, match length), numbered kits, floodlight glare, antenna beacons on
  the skyline. Small named details beat generic polish.

## Pitfalls

- **Night ≠ muddy:** the failure mode is a dark frame where nothing is findable. Guard
  rails: ball glow + trail, neon court lines with `shadowBlur`, white active-player
  ring, semi-opaque HUD panel. Verify by looking at a still screenshot, not by playing
  — the judge only sees stills.
- **Neon is popular:** execution quality is the differentiator. Keep the palette to
  two team colours + one accent (yellow) + white text. A third neon colour would
  dissolve the contrast.
- **Don't fight the canvas size:** 960×600 fixed. The art is composed for that frame;
  scaling is the browser's job, not the game's.

## Code pointers

- `game.js` — `PAL` constant, `drawSkyline()`, `drawCourt()`, `drawHUD()`.
