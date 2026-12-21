# Game UI / UX

**Example pattern:** a fixed top-centre scoreboard + clock, a heat
meter, state banners (kickoff / goal / final), and a one-line control hint.

## Pattern

- **Fixed HUD, top-centre:** one rounded panel holds team names, big score (`0 — 0`,
  30 px bold), and the clock in yellow underneath. It never moves, never hides, and is
  drawn last-ish so nothing covers it. The design rule: ball, both goals, scoreboard
  and clock legible in *every* still.
- **One banner system:** `banner(title, sub)` draws the same gold-bordered panel for
  KICKOFF, GOAL!, and the final result. Same position, same type scale — the eye learns
  where to look once.
- **Heat meter bottom-left:** label + bar + one-line explainer. At 100 it flips to a
  "POWER SHOT READY!" label instead of growing a second UI element.
- **End screen is a state, not a page:** `state === 'end'` dims the court and shows the
  result + "Press R to play again". No navigation, no reload, no lost context.
- **Controls hint outside the canvas:** the HTML `#hint` line under the canvas keeps
  the canvas itself clean for screenshots.

## Pitfalls

- **Don't put the HUD where the action is:** top-centre sits above the court (court
  starts at y=110, HUD ends at y=76) — players and ball never pass under it.
- **Clock format:** `MM:SS` with zero padding (`02:00`, `00:00`). A raw second count
  reads as a bug.
- **Contrast on dark:** HUD panel is `rgba(4,8,20,.82)` — semi-opaque so the skyline
  behind it doesn't fight the white score text.

## Code pointers

- `game.js` — `drawHUD()`, `banner()`, `fmtClock()`. Hint line: `game/index.html`.
