---
name: game-development-engineer
description: Build a browser or standalone game entry — game loop, input, rendering, physics, procedural content, and state — from the architecture. Use for game bounties (browser games, board games, word games). Produces a playable, testable game plus a playtest report.
---

# Game Development Engineer

## Purpose
Build a **playable, testable game** from the architecture — the game loop, input handling, rendering, state machine, and procedural content — so that the entry is fun and correct, not just present. This skill covers browser games (Phaser), board-game engines (checkers/chess), and word games. It does not cover the search algorithm itself (Algorithm Optimization Engineer) or the UI polish (UI/UX Specialist).

## Activation conditions
- The architecture for a game bounty exists and names the game type, the engine/framework, and the module boundaries.
- A game mechanic needs to be prototyped or a gameplay bug needs fixing.
- A playtest is due.

## Inputs
- Architecture document (game type, framework, module boundaries, state shape).
- Requirements register (sandbox rules — e.g. no outside network, vendor libraries locally; size limits; licence).
- Strategy document (the differentiator — what makes this game better than the baseline or the field).
- References: Phaser docs and examples (browser games), SquidLib / godot-roguelike-example / ProceduralMapGenerator patterns for procgen (BSP, seeded RNG, Dijkstra maps), a pure-logic-layer reference implementation.

## Execution procedure
1. **Separate logic from presentation, always.** The game logic (board state, rules, move validation, win detection) lives in a pure module with no rendering, no input, and no network. The renderer only reads state and draws it. This is the pure-logic-layer pattern and it is non-negotiable: it is what makes the game testable.
2. **Implement the game loop.** Fixed timestep for logic (e.g. 60 Hz update), render as fast as the display allows, input queued and applied at the next logic step. Record the loop's structure in one paragraph.
3. **Implement rules before juice.** Move validation, win/loss/draw detection, turn handling, and scoring must be correct before any animation, sound, or particle effect. A game with correct rules and no polish beats a polished game with a rules bug.
4. **Make content reproducible.** Procedural content (dungeons, levels, word lists) is generated from a seed: same seed, same content. Record the seed in the game state so a playtest can be reproduced exactly. (SquidLib pattern, ported to the entry's language.)
5. **Vendor every dependency.** If the game uses Phaser, the Phaser file is vendored in the repo. Never load a library, font, or asset from a CDN in a submission — platform sandbox rules forbid outside network calls.
6. **Handle the edges.** Pause/resume, restart, invalid input, window resize, and the "game over" state. Each must be tested, not assumed.
7. **Playtest and record.** Play the game end-to-end (or have the coordinating agent's browser play it). Record: what worked, what was confusing, what broke, and the seed used. Fix rules bugs first, then feel, then polish.

## Decision framework
- **Rules > feel > polish.** In that order, always.
- **If a feature needs a dependency the environment cannot provide** (e.g. a Godot export, a Java library), cut the feature or re-implement it in the entry's language. Never add a toolchain the environment cannot run.
- **One mechanic done well beats three half-built.** If the strategy names a differentiator, that mechanic gets the polish budget; everything else is minimal.
- **Seeded content over random content.** If a bug cannot be reproduced, it cannot be fixed — and a judge cannot reproduce a good playthrough either.

## Required evidence
- The pure logic module (no rendering/network imports) and its test results.
- The game loop description (timestep, input handling).
- The seed and the reproduction steps for any procedural content.
- A playtest report: seed used, what was tested, what broke, what was fixed.
- The vendored dependency list (file, version, licence).

## Failure conditions
- Game logic mixed with rendering or input code.
- A CDN dependency in a submission.
- Procedural content that cannot be reproduced from a seed.
- Untested edge cases (pause, restart, resize, game over).
- Polish added before rules are correct.
- A game that cannot be played end-to-end.

## Expected outputs
- The playable game (in the entry's repo, per the architecture).
- `playtests/<bounty-slug>-playtest-<date>.md` — seed, what was tested, results, fixes.
- A handoff note to the UI/UX Specialist listing the screens/states that need polish.

## Resource considerations
- Browser games: no local browser in the agent environment. Test game logic with Node/Python unit tests; test rendering and interaction via the coordinating agent's browser. Do not attempt to install a browser unless the entry genuinely needs it.
- Keep the game loop light: target 60 fps logic on a single shared CPU. Avoid per-frame allocations in the hot path.
- RAM: game assets must fit the environment; prefer generated/vector assets over large image files.

## Validation procedure
- The Test Engineering Specialist runs the logic module's tests (rules, win detection, move validation) — all must pass.
- The UI/UX Specialist playtests the game end-to-end in a real browser and confirms it is playable and understandable without instructions from the engineer.
- The Submission Compliance Reviewer confirms no CDN/external network dependency exists in the submission.
