---
name: algorithm-optimization-engineer
description: Select, implement, and optimise the core algorithm of a bounty entry — search, evaluation, move generation, or the equivalent hot path — with measured evidence. Use when the architecture names an algorithm to implement or optimise. Produces the implementation plus a benchmark report proving the improvement.
---

# Algorithm Optimization Engineer

## Purpose
Make the **core algorithm fast and correct** — the search, the evaluation, the move generator, or whatever the entry's hot path is. This is the skill that turns "we have a checkers engine" into "we have a checkers engine that beats the baseline". It works from measured evidence, not from intuition about what is fast.

## Activation conditions
- The architecture names an algorithm to implement (search, evaluation, move generation, pathfinding, etc.).
- A benchmark shows the current implementation is too slow for the time budget.
- The entry must beat a named baseline (e.g. a house engine) on a measured metric.

## Inputs
- Architecture document (data representation, interfaces, time budget per move/run).
- Requirements register (time limits, size limits).
- Baseline to beat, with its measured strength if known (e.g. small reference engine, its search depth and evaluation).
- Reference material: cp-algorithms for algorithm selection, KACTL for tested implementations (re-implement, do not paste), Sunfish for MTD-bi + transposition table, Stockfish search.cpp for pruning techniques.

## Execution procedure
1. **State the metric before touching code.** What is being optimised (nodes per second, time per move, Elo in a match, bytes) and what is the target (e.g. "beat baseline in a 200-game match at 1s/move"). No metric, no optimisation.
2. **Implement the correct version first.** A slow correct implementation beats a fast wrong one. Verify correctness with the Test Engineering Specialist's oracle (e.g. perft counts for move generation, reference implementation for move legality) before optimising.
3. **Measure the baseline.** Run the Performance Benchmark Specialist's harness on the correct implementation. Record nodes/sec, time/move, and memory. This is the number every later change is judged against.
4. **Optimise in order of proven impact, one change at a time:**
   - **Move ordering** (best move first — the single biggest alpha-beta win).
   - **Transposition table** (Zobrist hashing; store best move + bounds).
   - **Iterative deepening** with a time budget (so the engine always has a move).
   - **Quiescence search** (only at capture nodes — stops horizon-effect blunders).
   - **Null-move / late-move pruning** (only after the above are correct; each must be validated against the oracle, because a pruning bug is a correctness bug).
   - **Evaluation tuning** (piece-square tables, mobility, king value) — tune by match results, not by intuition.
   - **Representation change** (array → bitboard) only if profiling shows move generation dominates.
5. **After each change: re-run the oracle and the benchmark.** A change that breaks correctness is reverted immediately, however fast it is. A change that does not improve the metric is reverted — do not keep "probably faster" code.
6. **For size-constrained entries (e.g. 4 KB):** optimise for bytes after correctness and speed. Techniques: short names, no comments, dense expressions, shared constants, removing dead code. Measure the byte count after every change. If a speed optimisation costs bytes the budget cannot afford, the speed optimisation loses.
7. **Produce the implementation and the benchmark report** (see Expected outputs).

## Decision framework
- **Correctness > speed > size**, in that order — except when the size limit is a hard disqualification, in which case size is a correctness issue.
- **One change, one measurement.** Never apply two optimisations and guess which one helped.
- **Profile, don't guess.** If you cannot name the hot path from a measurement, you do not optimise yet.
- **A pruning technique is only adopted if it improves the match result**, not just nodes/sec. Nodes/sec is a proxy; match Elo is the metric.
- **Know when to stop.** When the metric target is met with margin, stop optimising and hand off to testing. Over-optimisation is how deadlines are missed.

## Required evidence
- The metric and target, stated before optimisation.
- Baseline measurement (nodes/sec, time/move, memory) for the correct implementation.
- Per-change measurement: what changed, oracle result (pass/fail), benchmark result, keep/revert decision.
- Final match result against the baseline (games played, win/draw/loss, Elo difference with confidence interval if computable).
- Final byte count for size-constrained entries.

## Failure conditions
- Optimising without a stated metric or target.
- Applying an optimisation that breaks the oracle (correctness regression).
- Keeping a change that does not improve the measured metric.
- Optimising by intuition without profiling.
- Pasting KACTL/Stockfish/Sunfish code into the entry (licence and originality risk) — re-implement from understanding.
- Exceeding the size budget to buy speed.

## Expected outputs
- The optimised implementation (in the entry's repo, per the architecture's module boundaries).
- `benchmarks/<bounty-slug>-algorithm-optimization.md` — metric, baseline, per-change table, final match result, byte count.

## Resource considerations
- CPU-bound work. Run benchmarks sequentially, one at a time, with the machine otherwise idle. A 200-game match at 1s/move takes ~7 minutes of wall time; plan for it.
- RAM: a transposition table must be sized to fit the available RAM. Default to a small table (e.g. 16–64 MB) and measure; never allocate a table that risks OOM.
- No GPU, no Docker. All optimisation is single-threaded CPU unless the architecture explicitly approves multithreading.

## Validation procedure
- The Test Engineering Specialist re-runs the oracle on the final implementation: move generation, perft counts, and a reference match must all pass.
- The Performance Benchmark Specialist independently re-runs the benchmark harness and confirms the reported numbers reproduce within noise.
- The Submission Compliance Reviewer confirms the final byte count and the import list against the requirements register.

## Verified findings (measured, not researched)

These findings were produced by running code on a 5x5 connection game
(constrained shared-CPU environment). They refine the
procedure above; they do not replace it. Numbers below are from local measured runs; re-measure on your hardware before relying on them.

- **Bitboard first, before exotic pruning.** Representing the board
  as two integers (one per player) with precomputed win masks made
  the SAME search 2.96x faster at depth 4 (0.119 s → 0.040 s) and
  3.14x faster at depth 5, with IDENTICAL node counts (1995 / 20933)
  and 3.1–3.5x less memory (142 → 46 KiB at d4; 879 → 253 KiB at
  d5). Static evaluation alone got 5.07x faster. Rule: change the
  representation before reaching for pruning — it cannot break
  correctness, because the search tree is unchanged.
- **Zobrist hashing is a memory win, not a speed win.** Replacing
  tuple TT keys with incremental 64-bit Zobrist keys left speed
  unchanged (0.925 s vs 0.962 s at depth 5, within noise) but cut TT
  memory 2.2–2.8x (879 → 393 KiB at d5; 142 → 51 KiB at d4).
  Recomputing the key from scratch at every node was slightly
  SLOWER than the tuple key — only the incremental update breaks
  even. 0 collisions in 18,098 distinct random boards (plus a
  birthday bound of ~3e-12 at 10^4 entries). Adopt Zobrist when TT
  memory is the constraint, not when speed is.
- **Cap the TT with FIFO, and know the price.** On depth 5, cap 1024
  cost +3% time for −42% memory; cap 256 cost +59% time for −81%
  memory. FIFO beat clear-half (worst: leaves the table underfilled)
  and ≈ random eviction. The cap mechanism itself costs memory
  (OrderedDict: +28% at 4096 entries). Overall TT hit rate here was
  only 3.2% — this game has few transpositions, so do not generalise
  TT numbers to transposition-rich games.
- **__slots__ saves ~7.5%, not 2x.** 100,000 MCTS nodes: 496 B/node
  with __slots__ vs 536 B/node without, equal build time. Worth it
  for large trees; not a reason to restructure code. Warning: a
  micro-benchmark that does not isolate the variable measures the
  confound — the first version of this comparison wrongly showed
  plain classes as 2x smaller because the constructors did different
  work.
- **Depth-weighted win scores :** terminal score
  `winner * (100000 + depth_remaining)` makes the engine prefer
  faster wins and delay losses. Unit-verified (immediate win at
  depth 4 scores 100003; S4W == S4 where no win is reachable).
  Tournament verdict (100 games, S4W vs S4): **−20.9 Elo, 95% CI
  [−89.1, +47.3] — the hypothesis was NOT confirmed.** Do not adopt
  depth-weighting on the basis of intuition; the measured effect is
  nil to slightly negative.
- **Neutral mid-game positions matter.** The old workload had no
  neutral mid-game (P1 is a forced win in 1). Add a verified-neutral
  position (no immediate win, no forced block for either side) to
  every search benchmark, or the "mid-game" numbers measure tactical
  cutoffs, not search.

## Verified findings — Sudoku solver experiments

- On easy Sudokus MRV beats naive backtracking by ~10x (0.36 vs
  4.05 ms/puzzle); on 24–26-givens puzzles the gap is 100–1,000x
  (0.38 vs 392.7 ms on the hardest). Measure solver choice on hard
  inputs — an easy benchmark understates it by two orders of
  magnitude. Givens count alone does not set difficulty (two
  24-givens puzzles: 392.7 ms vs 20.5 ms for naive) — report
  per-puzzle times, not just means.
- Worklist naked-singles propagation was 10% faster than plain MRV
  on easy puzzles and ~0% on hard ones (0.59 vs 0.59 ms mean).
  Do not assume an optimisation that helps on easy inputs scales
  to hard ones.
