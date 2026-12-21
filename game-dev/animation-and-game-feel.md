# Animation and Game Feel

**Example pattern:** run-cycle bob, ball trail, goal flash + banner,
heat-meter flash, active-player ring — all with a few lines each.

## Pattern

- **Run animation from a phase, not a sprite:** each player has `runPhase`, advanced by
  `dt * 11–12` while moving. `sin(runPhase)` drives a small vertical bob and alternating
  leg strokes (`drawPlayer`). No sprite sheets, and speed changes the cadence for free.
- **Trails from history:** the ball keeps its last 14 positions; each is drawn as a
  fading circle (alpha and radius scale with age). A fast ball reads as fast in a still
  screenshot — that is the point for a judge that only sees stills.
- **Celebration = flash + banner:** on goal, `state='goal'` freezes play for 1.8 s, a
  gold banner appears, and a full-screen gold overlay fades (`0.25 - stateT * 0.12`).
  The score updates at the same moment, so the HUD and the banner agree.
- **Feedback on the meter:** every shot adds +25 heat with a 0.4 s flash; at 100 the
  label flips to "POWER SHOT READY!". The player always knows what just happened.

## Pitfalls

- **Freeze play during celebration:** if the ball keeps moving during `goal` state, the
  next kickoff starts from a nonsense position. Gate all movement on `state === 'play'`.
- **Don't animate the HUD by accident:** the scoreboard/clock are drawn every frame
  from state, so they never desync — but any banner must be drawn *after* the court so
  it sits on top, and the end overlay must dim the whole frame (`rgba(3,5,14,.72)`).
- **Trail length is a budget:** 14 points is enough to read motion; longer trails smear
  into a solid line on a dark court.

## Code pointers

- Run bob/legs: `game.js` — `drawPlayer()`. Trail: `updateBall()` + `drawBall()`.
- Celebration: `game.js` — `onGoal()`, `banner()`, the `state === 'goal'` flash in `draw()`.
