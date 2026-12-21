# Screenshot Composition

**Example pattern:** 4 staged screenshots (kickoff, shot on goal, goal
celebration, final whistle) that each read instantly as a match in progress.

## Pattern

- **Stage, don't hope:** real gameplay rarely lands the ball in frame at the right
  moment. The test uses `window.__game.setBall/setScore/setClock/startPlay` to place
  each moment, then waits a few hundred ms so the ball trail, rain, and banner settle
  into a natural-looking frame. The render is real; the *moment* is chosen.
- **Every frame must contain the checklist:** pitch, both goals, both teams, ball,
  scoreboard, clock. If any one is missing or unreadable, the shot fails — re-stage it.
- **Ball in flight beats ball at rest:** shot 02 sets the ball at (700, 300) with
  velocity (620, −40) and screenshots 350 ms later, so the trail is visible and the
  ball is near the goal. A static ball at centre reads as a menu screen.
- **Score and clock must tell a story:** kickoff 0–0 / 02:00, mid-action 1–0 / 01:23,
  celebration 3–0 / 01:01, final 3–1 / 00:00. A judge scanning four stills sees a match
  arc, not four copies of the same frame.
- **Fixed viewport:** 1000×700 browser window, canvas 960×600 centred. Same framing
  for all four shots, so they read as one game.

## Pitfalls

- **Don't screenshot during a transition:** the kickoff banner lasts 1.2 s and the
  goal banner 1.8 s — wait them out or stage around them, or the banner covers the
  action you wanted.
- **Check the PNG, don't trust the script:** the test asserts pixels are non-blank,
  but legibility (is the ball findable? is the clock readable?) needs a human eye on
  the actual file. Open all four after every visual change.
- **Celebration flash fades:** the gold overlay decays with `stateT`; screenshot ~0.5 s
  after the goal for the flash + banner together. Too late and it's just a banner.

## Code pointers

- `test.mjs` — the four staged `page.screenshot()` calls.
- `screenshots/` — `01-kickoff.png`, `02-shot-on-goal.png`,
  `03-goal-celebration.png`, `04-final-whistle.png`.
