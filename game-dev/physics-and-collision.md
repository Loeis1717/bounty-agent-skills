# Physics and Collision

**Example pattern:** ball glide with friction, wall bounces (walls in
play), goal-mouth detection, and player contact that dribbles and kicks.

## Pattern

- **Ball:** position + velocity, exponential friction (`v *= 0.35^dt` — a wet court
  glides, so friction is low), stop below speed 8. Trail updated after movement.
- **Walls in play:** top/bottom boards always bounce (`v *= -0.82`, slight energy loss).
  End walls bounce too — *except* inside the goal mouth (`inMouth`), where the ball
  passes through and a goal is checked (`ball.x < COURT.x - 6`). One boolean gates the
  whole "goal vs bounce" decision.
- **Player contact:** circle–circle overlap. Push the ball out along the contact normal
  (prevents sticking), then add a kick impulse proportional to the player's speed
  (`spd * 1.15`) when the player is moving into it. Standing still = gentle dribble
  push; running in = a real kick. No separate "kick" collision needed.
- **Shooting:** aim at the far goal with a small random vertical spread; speed 520,
  780 for a power shot. Shooting is a velocity assignment, not a teleport — the ball
  still obeys walls and friction afterwards.

## Pitfalls

- **Tunnelling:** a 780 px/s power shot moves ~13 px/frame at 60 fps — under the ball
  radius (9) plus goal depth, so it can't skip the mouth check. If speeds grow, add
  sub-stepping or a swept check.
- **Goal check ordering:** check the goal *before* player contact in the same frame,
  otherwise a defender standing in the mouth can push the ball back out after it
  crossed the line.
- **Clamp players, not just the ball:** players are clamped to the court each move, or
  AI chasing a ball near the wall walks off the pitch.

## Code pointers

- `game.js` — `updateBall()`, `onGoal()`, `tryShoot()`, `moveToward()` (clamping).
