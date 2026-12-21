# Responsive Controls

**Example pattern:** WASD/arrows to move, Space to shoot, Shift to
sprint, plus debug keys (`1` short match, `F` fast-forward, `R` restart).

## Pattern

- **Key-state map, not key events:** `keydown`/`keyup` maintain `keys[key] = true/false`;
  the loop reads the map each frame. Holding a key = continuous movement; tapping =
  one frame. This also makes diagonal movement trivial (two keys, normalize the vector).
- **Prevent default on Space/arrows:** `e.preventDefault()` on Space stops the page
  scrolling — without it the game jumps down the page on every shot.
- **Case-insensitive keys:** store `e.key.toLowerCase()` so `W` and `w` are the same key.
- **Auto-switch with hysteresis:** control passes to the cyan player nearest the ball,
  but only when clearly nearer (`- 40` margin). The active player gets a dashed white
  ring so the switch is visible, never mysterious.
- **Debug keys are first-class:** `1` (10 s match) and `F` (×4 time scale) exist so a
  human *or a test* can reach the final whistle in seconds. `timeScale` multiplies `dt`
  in the loop — everything (clock, AI, ball) speeds up together.

## Pitfalls

- **Don't read `keys` in the event handler:** shooting in the handler is fine (one
  action), but movement belongs in the loop, or frame rate changes the feel.
- **Cooldowns prevent machine-gun shots:** `kickCd = 0.35` s after every shot; without
  it, holding Space fires every frame.
- **Test the keys in the real browser:** the first test run "failed" keyboard movement
  because the game was still in its 1.2 s kickoff state — the input was fine, the
  *state gate* was the cause. Stage `startPlay()` before asserting input.

## Code pointers

- `game.js` — key listeners, `humanMove()`, `tryShoot()`, `timeScale` in `loop()`.
