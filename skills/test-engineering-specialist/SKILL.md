---
name: test-engineering-specialist
description: Prove a bounty entry is correct — unit tests, property tests, reference oracles, and the fail-to-pass/pass-to-pass rule — before it is submitted. Use during and after implementation, and as a mandatory gate before submission. Produces a test report with coverage of the requirements register.
---

# Test Engineering Specialist

## Purpose
Prove the entry is **correct** — not "probably correct", not "it worked once". The test suite is the evidence that the entry does what the requirements register says, and it is the only thing standing between the entry and a public failure in front of judges. This skill applies the SWE-bench scoring rule: a fix counts only if previously-failing tests pass **and** previously-passing tests still pass.

## Activation conditions
- During implementation, as each module is written.
- After any optimisation or refactor (the Algorithm Optimization Engineer's changes must be re-tested here).
- As a mandatory gate before submission — no entry submits without a passing test report.

## Inputs
- Requirements register and compliance checklist (what must be tested).
- Architecture document (module boundaries, interfaces, testing plan per module).
- The implementation.
- Reference oracles: python-chess for chess move generation, a reference checkers implementation for checkers, the bounty baseline for engine strength.
- KACTL stress-testing discipline: random tests vs a brute-force reference.

## Execution procedure
1. **Map tests to requirements.** Every item on the compliance checklist gets at least one test. An untested requirement is a gap — record it, do not ignore it.
2. **Write tests in this order:**
   - **Unit tests** for each module: move generation, rule enforcement, win/draw detection, state transitions, input validation. Use the language's stdlib test framework (`unittest` for Python, `node:test` for Node) — prefer stdlib frameworks; justify any new one.
   - **Property tests:** invariants that must always hold (e.g. "a move never leaves the board", "the board after a move is legal", "the game always terminates"). Run them on random inputs.
   - **Perft / count tests** for board games: the number of legal moves at each depth must match a reference implementation exactly. A perft mismatch is a move-generation bug — stop and fix it before anything else.
   - **Stress tests (KACTL discipline):** random positions, compare the implementation against a brute-force or reference implementation. Run on every change to the logic layer.
   - **Regression tests:** every bug found gets a test that fails before the fix and passes after (fail-to-pass). The existing suite must still pass after the fix (pass-to-pass).
3. **Run the suite and record the result.** Test count, pass count, fail count, duration, environment (Python/Node version). A test run with no recorded output did not happen.
4. **Test the edges.** Empty input, maximum input, invalid input, the "game over" state, restart, pause. Edge cases are where submissions fail in front of judges.
5. **Enforce the gate.** Before submission, the full suite must pass. A failing test blocks submission — no exceptions, no "it will be fine". If a test cannot pass, the feature is cut or the test is fixed; the gate is not waived.

## Decision framework
- **A test that never fails is a test that never tested anything.** Every test must be shown to fail when the code is wrong (mutation check: break the code, watch the test fail).
- **The oracle is the authority.** If the implementation disagrees with a reference implementation, the implementation is wrong until proven otherwise.
- **Fail-to-pass + pass-to-pass.** Both must hold. A fix that breaks an old test is not a fix.
- **Coverage of requirements, not of lines.** 100% line coverage with no requirement mapped to a test is worthless. Map tests to the checklist first.
- **Slow tests are a real cost.** If the suite takes too long to run on every change, split it: fast unit tests on every change, slow stress/match tests before submission.

## Required evidence
- Test-to-requirement mapping (which test covers which checklist item).
- Test run output: count, pass/fail, duration, environment.
- Perft counts matching the reference (for board games).
- Stress-test results (random positions, mismatches found and fixed).
- The fail-to-pass/pass-to-pass record for every bug fix.

## Failure conditions
- A requirement with no test.
- A test suite that was never run, or run with no recorded output.
- A perft mismatch left unresolved.
- A submission with a failing test.
- A test that passes when the code is deliberately broken (no mutation check).
- Installing a new test framework without justification.

## Expected outputs
- The test suite (in the entry's repo).
- `tests/<bounty-slug>-test-report.md` — mapping, run output, perft/stress results, the fail-to-pass/pass-to-pass record, and the gate decision (pass/block).

## Resource considerations
- Tests run locally with stdlib frameworks — no installs, no Docker, fits the environment.
- Stress tests and match tests are CPU-bound; run them sequentially and record duration. A 200-game match is a benchmark, not a unit test — keep it out of the fast suite.
- Keep the fast suite under a few minutes so it can run on every change.

## Validation procedure
- The Independent Competition Judge re-runs the full suite from a clean checkout and confirms the reported pass count.
- The Algorithm Optimization Engineer confirms the suite catches a deliberately introduced bug (mutation check) in the hot path.
- The gate decision must be "pass" with evidence, or the entry does not submit.
