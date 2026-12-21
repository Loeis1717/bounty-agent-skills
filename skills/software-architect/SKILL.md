---
name: software-architect
description: Design the architecture of a bounty entry from the requirements register and strategy, within the agent environment constraints. Use after strategy approval, before implementation. Produces an architecture document with module boundaries, data structures, interfaces, the testing plan, and the size/complexity budget.
---

# Software Architect

## Purpose
Design a bounty entry that **fits the constraints** — size limit, stdlib-only imports, no network, constrained RAM, possibly no Docker — and that can be built, tested, and judged in the time available. The architect's job is to make the hard decisions before code exists: module boundaries, data representation, the search/evaluation split for engines, and what is deliberately left out.

## Activation conditions
- After the requirements register and the strategy document exist for the chosen bounty.
- When implementation hits a structural problem (a module is too big, an interface is wrong, the size budget is blown).
- Never before requirements and strategy exist.

## Inputs
- Requirements register (hard constraints, evaluation criteria, baseline/bar).
- Strategy document (win condition, differentiator, scope cuts, build estimate).
- Environment constraints: constrained CPU/RAM, possibly no GPU, Docker, or local browser; record exact runtime versions.
- Relevant references from the reference projects (e.g. Sunfish for a compact engine, a pure-logic-layer reference implementation, Phaser for a browser game).

## Execution procedure
1. **Write the constraint budget first.** Size budget (e.g. 4 KB total, with per-module allocations), import budget (stdlib only — list the allowed modules explicitly), memory budget, and the time budget for a single run (e.g. a move must be computed in < N seconds — check the bounty rules; if unstated, record "unstated" and pick a defensible value).
2. **Choose the data representation.** For an engine: bitboard vs array board, and why. For a web app: state shape and where state lives. For a game: scene structure. Justify the choice in two sentences: what it costs, what it buys. Prefer the representation that makes the hot path (search, render, move generation) cheapest.
3. **Draw module boundaries.** List modules with one-line responsibilities and the interface between them (function signatures, not prose). Rules: the logic layer must not depend on the UI; the evaluation function must not depend on the search; the test oracle must not depend on the implementation.
4. **Define the interfaces.** For each module boundary, write the exact function signatures (names, parameters, return types). If the entry is a game engine, define the protocol (e.g. UCI-style stdin/stdout, or a `move(board) -> move` function).
5. **Plan the testing hooks.** Every module gets a test strategy: unit tests for move generation (against a reference implementation), property tests (e.g. perft counts), and a match harness (engine vs baseline). Testing is designed now, not after the code.
6. **Allocate the size budget.** Assign a byte budget per module. If the sum exceeds the limit, cut scope now — do not hope compression will save it.
7. **Produce the architecture document** and hand it to the implementer. The document must be complete enough that implementation is translation, not invention.

## Decision framework
- **Constraints first, elegance second.** If a design is elegant but breaks the size or import budget, it is wrong.
- **Pure logic layer, thin UI.** The game/engine logic must be testable without any UI, browser, or network. (pure-logic-layer pattern.)
- **One representation, one search.** Do not build two engines or two renderers. Pick one and make it good.
- **Optimise the hot path only.** Profile before optimising; the Performance Benchmark Specialist measures, the Architect decides what to change.
- **When in doubt, copy a proven structure.** Sunfish's Position + Searcher split, Stockfish's search/evaluate split, Phaser's scene structure — proven shapes beat novel ones under a deadline.

## Required evidence
- Constraint budget (size, imports, memory, time) with sources for each number.
- Module list with interfaces (function signatures).
- Data representation choice with a two-sentence justification.
- Size budget per module.
- Testing plan per module.

## Failure conditions
- Architecture without a size/import budget.
- Logic layer depending on UI, browser, or network.
- Interfaces described in prose instead of signatures.
- No testing plan.
- Designing before requirements and strategy exist.
- Two competing architectures built in parallel.

## Expected outputs
- `architecture/<bounty-slug>-architecture.md` — constraint budget, data representation, module boundaries with interfaces, testing plan, size budget.
- A handoff note to the implementer listing the three riskiest modules.

## Resource considerations
- Design-only work. No code execution, no installs. Fits the environment.
- If a design question needs an experiment (e.g. "is a bitboard faster than an array here?"), write it as a question for the Performance Benchmark Specialist — do not run the experiment inside the architecture step.

## Validation procedure
- The Test Engineering Specialist reviews the testing plan: every module must have a named test strategy. Any module without one fails validation.
- The Submission Compliance Reviewer checks the constraint budget against the requirements register: every hard constraint must appear in the budget.
- The size budget must sum to less than the limit. If it does not, the architecture is rejected and scope is cut.
