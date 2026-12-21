---
name: pathfinding-engineer
description: Implement and compare grid pathfinding (BFS, Dijkstra, A*) for a game or tool entry, with measured optimality and speed. Use when an entry needs navigation, routing, or shortest-path computation on a grid or graph. Produces the pathfinding module plus a benchmark proving which algorithm fits the entry's cost model.
---

# Pathfinding Engineer

## Purpose
Pick the **right shortest-path algorithm for the entry's cost model**
and prove it with measurements — not with the textbook claim that
"A* is best". BFS, Dijkstra, and A* answer different questions, and
on weighted terrain the wrong choice costs real path quality. This
skill is written from measured results on seeded grids (measured experiments): every number below was produced by running code.

## Activation conditions
- The entry needs a path on a grid or graph (game movement, routing,
  dungeon connectivity, puzzle solving).
- The cost model is known: unweighted (every step costs 1) or
  weighted (terrain costs differ).
- A generator for test grids exists (seeded, with a reachability
  check); pathfinding must never be tuned on a single hand-made map.

## Inputs
- Grid/graph definition (size, movement rules, terrain costs,
  blocked cells), start and goal.
- Cost model: what a path costs (steps? terrain cost? time?).
- Time and memory budget per query.

## Execution procedure
1. **State the metric before touching code.** Path cost (not path
   length, unless the cost model is unweighted), nodes expanded, time
   per query, peak memory. The oracle is Dijkstra: it is
   cost-optimal by construction, so every other algorithm is judged
   against its cost.
2. **Implement Dijkstra first and use it as the oracle.** A*(w=1)
   must equal Dijkstra's cost on every test grid — if it does not,
   the heuristic is not admissible or the implementation is wrong.
   Measured: A*(w=1) matched Dijkstra on all 5 seeds at 20x20 and
   50x50 (and in the benchmark at 100x100).
3. **Do not use BFS on weighted terrain.** BFS minimises STEPS, not
   cost. Measured on weighted grids (obstacles 0.25, rough cost 3 at
   0.15): BFS paths cost +16.4% more than optimal at 20x20 and
   +25.5% at 100x100. On unweighted grids BFS is fine — verified:
   BFS cost equals Dijkstra cost when all terrain costs are 1.
4. **Tune the A* heuristic weight by measurement.** w=1 is admissible
   and optimal; w>1 is faster but suboptimal. Measured at 100x100
   (5 seeds): w=2 expands 8–18x fewer nodes than w=1 (414 vs 4487)
   and runs ~10x faster (0.0012 s vs 0.0131 s) at +12.6% path cost;
   w=5 expands slightly fewer nodes again (350) but costs +33.8% —
   WORSE than BFS's path. The tradeoff is not monotone in value: w=2
   is the sweet spot on these grids, w=5 is a trap. Measure it on
   YOUR grids before choosing.
5. **Use a flat closed set for large grids.** A* with a bytearray
   closed set and flat g-score list expands the same nodes as the
   set-based version but uses 2.7x less memory at 100x100 (275 KiB
   vs 738 KiB) and is slightly faster (0.0112 s vs 0.0131 s). Same
   algorithm, cheaper representation — the representation change is
   worth it once the grid exceeds ~50x50.
6. **Validate every path structurally.** Consecutive cells adjacent,
   no blocked cells, correct endpoints, and path cost equal to the
   sum of entered terrain costs. A path that fails any of these is a
   bug, however good its cost looks.
7. **Test the edges:** start == goal (path [start], cost 0),
   unreachable goal (return None, do not loop forever), 1x1 grid.

## Decision framework
- **Cost model decides the algorithm.** Unweighted: BFS (simplest,
  fastest). Weighted and optimal required: Dijkstra or A*(w=1).
  Weighted and speed matters more than optimality: A*(w=2) — but
  only after measuring the suboptimality on representative grids.
- **Optimality is a test, not a claim.** A* is optimal only if the
  heuristic is admissible (never overestimates). Prove it by equality
  with Dijkstra on the test set.
- **Nodes expanded is the portable metric; wall time is the
  environment metric.** Report both.
- **Know when to stop.** When the chosen algorithm meets the time
  budget with margin on the largest grid, stop tuning.

## Required evidence
- The cost model, stated before implementation.
- Dijkstra costs on the test set (the oracle numbers).
- Per-algorithm table: nodes expanded, time, peak memory, path cost,
  suboptimality % vs Dijkstra, on at least 3 grid sizes x 5 seeds.
- The heuristic-weight tradeoff table (w=1, 2, 5 or equivalent).
- Path-validity checks passing on every test grid.

## Failure conditions
- Using BFS where terrain costs differ (silent suboptimality).
- An inadmissible heuristic presented as optimal (w>1 without
  measuring the cost).
- Tuning on a single hand-made map.
- A path that is never validated structurally.
- An unbounded search with no unreachable-goal handling.

## Expected outputs
- The pathfinding module (BFS, Dijkstra, A* with weight parameter
  and closed-set representation switch).
- `results/pathfinding_results.json` — per-size, per-algorithm table.

## Resource considerations
- CPU-bound and light: even 100x100 Dijkstra runs in ~0.016 s here.
  The binding constraint is memory on large grids (Dijkstra 916 KiB
  peak at 100x100 with dict-based state; A* bytearray 275 KiB).
- Seeded grid generation with a reachability check is part of the
  cost — generate the test set once and reuse it.

## Validation procedure
- The Test Engineering Specialist re-runs the suite: A*(w=1) ==
  Dijkstra on every grid, BFS == Dijkstra on unweighted grids,
  inflated A* never beats Dijkstra, paths structurally valid,
  start==goal and unreachable cases handled.
- The Performance Benchmark Specialist independently re-runs the
  benchmark and confirms the numbers reproduce within noise.
