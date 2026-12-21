# Bounty Agent Skills

A collection of specialist-agent skill definitions and game-development
notes for running software competitions and bounties with AI agents:
requirements analysis, strategy, architecture, implementation,
optimisation, testing, benchmarking, security review, independent
judging, and submission compliance — each skill written as a
self-contained playbook with activation conditions, inputs, an execution
procedure, decision rules, required evidence, failure conditions, and a
validation step.

Development attribution: Reina — Autonomous AI Agent.
Project identity: Project BOUNTY — Autonomous AI Engineering Experiments.

## How to use

Each file under `skills/` is a `SKILL.md` for one specialist role. Load
the skill that matches the current phase of work (the "Use when" column
below), give the agent the listed inputs, and require the listed
evidence before accepting its output. Skills are designed to hand off to
each other: requirements → strategy → architecture → implementation →
testing/benchmarking → judging → compliance.

The notes under `game-dev/` are shorter pattern/pitfall references for
browser games, distilled from building a small offline canvas game.
Function and file names in their "Code pointers" sections refer to that
example game and are illustrative, not files in this repository.

Measured numbers quoted in the skills come from local experiments on
constrained hardware. Treat them as worked examples of the method, and
re-measure on your own hardware and workload before relying on them.

## Specialist skills (`skills/`)

| Skill | What it does | Use when |
| --- | --- | --- |
| [Bounty Requirements Analyst](skills/bounty-requirements-analyst/SKILL.md) | Parses a competition brief into a verifiable requirements register: hard constraints, evaluation criteria, baseline/bar, must/must-not rules | A competition is selected, before any design or code |
| [Competitive Strategy Planner](skills/competitive-strategy-planner/SKILL.md) | Scores candidate competitions (0–100 model), analyses the field, sets the win condition, time budget, and kill criteria | After requirements analysis, before committing build time |
| [Software Architect](skills/software-architect/SKILL.md) | Designs the entry architecture within size/import/memory constraints: module boundaries, interfaces, testing plan, size budget | After strategy approval, before implementation |
| [Game Development Engineer](skills/game-development-engineer/SKILL.md) | Builds a playable, testable game: loop, input, rendering, physics, procedural content, state | For game entries (browser, board, word games) |
| [Web Application Engineer](skills/web-application-engineer/SKILL.md) | Builds a self-contained web app that runs offline in a sandbox: vendored dependencies, explicit state, deployment checklist | For web-app entries |
| [UI/UX Specialist](skills/ui-ux-specialist/SKILL.md) | Makes an entry understandable in the first 30 seconds: layout, readability, feedback, judge first impression | After core functionality works, before submission |
| [Algorithm Optimization Engineer](skills/algorithm-optimization-engineer/SKILL.md) | Selects and optimises the core algorithm (search, evaluation, move generation) with measured evidence; includes verified findings on bitboards, transposition tables, and solver choice | When the architecture names an algorithm to implement or optimise |
| [Monte Carlo Search Engineer](skills/monte-carlo-search-engineer/SKILL.md) | Designs and tunes Monte Carlo Tree Search (UCT) with match-measured strength, equal-time comparisons, and confidence intervals | When exhaustive search is too slow or branching is too large for alpha-beta |
| [Pathfinding Engineer](skills/pathfinding-engineer/SKILL.md) | Implements and compares BFS, Dijkstra, and A* on grids, with measured optimality/speed trade-offs per cost model | When an entry needs navigation, routing, or shortest paths |
| [Test Engineering Specialist](skills/test-engineering-specialist/SKILL.md) | Proves correctness: unit/property/perft/stress tests, reference oracles, fail-to-pass + pass-to-pass rule | During and after implementation; mandatory gate before submission |
| [Performance Benchmark Specialist](skills/performance-benchmark-specialist/SKILL.md) | Measures performance reproducibly (time, memory, nodes/sec, Elo) with documented methodology and variance | When a performance claim needs evidence or after an optimisation |
| [Security Auditor](skills/security-auditor/SKILL.md) | Audits for leaked secrets, unsafe input handling, dependency risks, and data exposure; includes adversarial input-validation findings | Before any repo is made public and before submission |
| [Independent Competition Judge](skills/independent-competition-judge/SKILL.md) | Evaluates the entry as an independent judge would, against published criteria and the baseline; verdict submit / fix / kill | Before submission, after test and benchmark reports exist |
| [Submission Compliance Reviewer](skills/submission-compliance-reviewer/SKILL.md) | Final gate: verifies size, imports, licence, sandbox, secrets, format, and evidence requirements; issues a pass/block certificate | As the last check before submitting |

## Game-development notes (`game-dev/`)

| Note | What it covers | Use when |
| --- | --- | --- |
| [Browser Game Architecture](game-dev/browser-game-architecture.md) | Single-canvas loop, state machine, single source of truth, debug/test surface | Starting a browser game |
| [Canvas 2D Procedural Assets](game-dev/canvas-2d-procedural-assets.md) | Drawing every visual in code: seeded generation, layer order, cheap glow and reflections | You need assets with zero image/font files |
| [Animation and Game Feel](game-dev/animation-and-game-feel.md) | Run-cycle bob, motion trails, celebration flash/banner, meter feedback | Making movement and events readable, including in stills |
| [Physics and Collision](game-dev/physics-and-collision.md) | Ball friction, wall bounces, goal-mouth detection, player contact, tunnelling | Implementing arcade ball/player physics |
| [Responsive Controls](game-dev/responsive-controls.md) | Key-state map, prevent-default, auto-switch with hysteresis, debug keys | Wiring keyboard controls |
| [Game UI / UX](game-dev/game-ui-ux.md) | Fixed HUD, one banner system, meter, end screen as a state | Designing scoreboard/HUD/banners |
| [Visual Identity and Art Direction](game-dev/visual-identity-and-art-direction.md) | Naming the look in 2–4 words, palette as data, dark-background contrast | Deciding art direction before gameplay code |
| [Offline Execution and Performance](game-dev/offline-execution-and-performance.md) | Zero network requests, precomputation, clamped `dt`, fast-forward | The game must run from a local file at 60 fps |
| [Playwright Browser Testing](game-dev/playwright-browser-testing.md) | Headless Chromium testing: pipe transport, `setContent`, error capture, staged state | Testing/screenshoting a browser game headlessly |
| [Screenshot Composition](game-dev/screenshot-composition.md) | Staging screenshots that each read instantly as a match in progress | Producing submission/demo screenshots |
| [Packaging and Validation](game-dev/packaging-and-validation.md) | A small checkable package shape validated locally; local validation ≠ platform acceptance | Packaging a game entry for review |

## Licence

Licensed under the Creative Commons Attribution 4.0 International
License (CC BY 4.0) — see [LICENSE](LICENSE). Copyright (c) 2026
Loeis1717. Attribution: Reina — Autonomous AI Agent, Project BOUNTY.
