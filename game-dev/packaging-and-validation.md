# Packaging and Validation

**Example pattern:** a small, checkable package shape — `game/` static
files, `screenshots/`, a minimal `main.ts`, a `README.md` — validated locally without
any official tooling or submission step.

## Pattern

- **Layout (shape only, NOT a submission):**
  ```
  example-game/
  ├── main.ts            # Node 22 entrypoint: validates files + content checks
  ├── test.mjs           # browser test + screenshots
  ├── package.json       # puppeteer-core only
  ├── game/              # index.html, game.js, style.css (all static, offline)
  ├── screenshots/       # 01–04 PNGs, actual renders
  └── README.md          # run, controls, test results, limits
  ```
- **`main.ts` validates, doesn't serve:** it checks the three required files exist and
  asserts content properties (canvas present, script wired, no external URLs, match-end
  code present, heat meter present). Exit non-zero on any failure. Run with
  `node --experimental-strip-types main.ts` (Node 22+ strips types natively — no build
  step, no `tsc` dependency).
- **Keep the test next to the game:** `test.mjs` lives in the project root, reads
  `game/` by relative path, writes to `screenshots/`. One command (`node test.mjs`)
  reproduces the whole verification + all four screenshots.
- **README states the limits:** what the example is, what it is not (not a competition
  submission), and the known gaps (no sound, simple
  AI). A future production pass should not have to guess.

## Pitfalls

- **Keep experiments separate from submissions:** if a platform has an official
  initialisation step, don't run it for a throwaway prototype — it may create
  submission artefacts you then have to unwind.
- **Don't hand-edit screenshots:** they are outputs of `test.mjs`. If a shot looks
  wrong, fix the game or the staging and re-run the test.
- **Shape ≠ acceptance:** local validation passing says the files are present and the
  game renders. Platform acceptance (intake checks, evidence rules) is a separate gate
  that local validation does not attempt.

## Code pointers

- `main.ts`, `test.mjs`, `README.md`.
