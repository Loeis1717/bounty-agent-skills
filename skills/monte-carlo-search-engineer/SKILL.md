---
name: monte-carlo-search-engineer
description: Design, implement, and tune Monte Carlo Tree Search (UCT) for a game or sequential-decision entry, with measured strength against a named opponent. Use when exhaustive search is too slow or the branching factor is too large for alpha-beta at the needed depth. Produces the MCTS engine plus match results (win/draw/loss, Elo difference with confidence interval) proving its strength.
---

# Monte Carlo Search Engineer

## Purpose
Build a **Monte Carlo Tree Search engine that wins games**, not a
textbook diagram. UCT is the algorithm; the engineering is in the
playout policy, the simulation budget, the state representation, and
the measurement that proves one variant beats another. This skill is
written from measured results on a 5x5 connection game (measured experiments): every number below was produced by running code.

## Activation conditions
- Alpha-beta cannot reach the needed depth (branching factor or time
  budget), or the game has no good static evaluation.
- A match harness exists (or can be built) with colour alternation and
  seeded openings — MCTS strength is only meaningful as a match result.
- A fast state representation exists (bitboard or equivalent); MCTS
  lives or dies on playouts per second.

## Inputs
- Game rules (legal moves, terminal test, win/draw) with an
  independent oracle (perft counts, a reference engine, or both).
- Opponent engines for matches (at minimum: greedy 1-ply and the
  current alpha-beta engine).
- Time budget per move and per match; RAM ceiling.

## Execution procedure
1. **State the metric before touching code.** Win/draw/loss and Elo
   difference vs a named opponent over a stated number of games
   (e.g. "MCTS-1000 vs greedy, 100 games, colours alternate"). Nodes
   and playouts/sec are diagnostics, not the metric.
2. **Implement UCT with an explicit value convention, written down
   before coding.** The convention that survived review here: each
   node stores wins for the player who MADE the move leading into the
   node; a draw adds 0.5. During selection the child move was made by
   the player to move at the parent, so child.wins/child.visits IS
   that player's win rate — no sign flip. A sign error here is silent:
   the search still runs, it just plays badly.
3. **Check for a terminal board BEFORE the playout.** A child created
   by a winning move is already terminal; playing on from it lets the
   simulation report the winner as the loser. Measured: this single
   bug made MCTS fail to find an immediate win on some seeds and to
   block an immediate loss at 5000 sims. After the fix, immediate
   wins are found at 500 sims on every seed tested.
4. **Use bitboards (or an equivalent compact representation) for
   playouts.** Measured on the test game: uniform playouts 31,079/s,
   tactical playouts 8,204/s. The win check after a playout move only
   tests the lines through the played cell (at most 7 masks here),
   not the whole board.
5. **Choose the playout policy by measurement, not by default.**
   - Uniform random: fastest per simulation, but a shallow tactical
     threat is visible in only ~1/19 of simulations (one random move
     in 19 is the blocking move). Tactical depth is diluted.
   - Tactical (take an immediate win, else block the opponent's
     immediate win, else random): 3.8x slower per playout, but the
     threat is visible in EVERY simulation. Measured vs greedy,
     40 games, 1000 sims: tactical +564 Elo [280, 847], uniform +470
     [248, 693]; tactical lost 0 games, uniform lost 0 too, but
     tactical won 37 vs 35. Adopt tactical when the game has frequent
     immediate threats; adopt uniform when it does not, and say which
     you measured.
6. **Tune the exploration constant C and the simulation budget by
   match, not by intuition.** Measured vs greedy (40 games):
   C=0.5 +436 Elo, C=1.414 +470 Elo — confidence intervals overlap,
   no significant difference. Sims at C=1.414: 500 sims +147 Elo (9
   losses), 1000 sims +470 (0 losses), 2000 sims +338 (2 losses) —
   more simulations did NOT significantly help against greedy at
   n=40. Do not assume more sims is better; measure it, and report
   the confidence interval.
7. **Final move = robust child (most visits)**, tie-broken by win
   rate, then lowest index. Do not pick the highest win rate: a child
   visited once with 1.0 is not a better move than a child visited
   400 times with 0.9.
8. **Determinism:** one Random(seed) per engine instance, draws
   continuing across calls, so a tournament run reproduces given a
   fixed call order. Tests assert the same seed gives the same move.

## Decision framework
- **Match Elo > playouts/sec > nodes.** A faster playout policy that
  loses games is a worse engine.
- **One change, one measurement.** Policy, C, and sims are tuned one
  at a time; changing two at once makes the result uninterpretable.
- **n=40 matches are tuning, not proof.** Report the 95% CI; if it
  includes 0, the difference is suggestive, not conclusive. Confirm
  a claimed improvement at n=100.
- **Colour alternation is mandatory.** On the test game at depth 4, the
  first player never lost in 100 self-play games. Any match without
  alternation and a colour-split report is meaningless.
- **Know when to stop.** When the metric target is met with margin,
  stop tuning and hand off to testing.

## Required evidence
- The value convention, stated in the code and in the report.
- Playout throughput (playouts/sec) for each policy.
- Time per move vs simulation budget (measured, not estimated).
- Match results: games, win/draw/loss, colour split, Elo difference
  with 95% CI, for every variant compared.
- The block/win tactical tests (immediate win found, immediate loss
  blocked) with the simulation count that achieves them.

## Failure conditions
- A playout that plays on from a terminal board (corrupts every
  simulation that passes through a won node).
- A sign error in backpropagation (wins credited to the wrong player).
- Tuning C or sims by intuition instead of by match.
- Reporting an Elo difference without the confidence interval or the
  colour split.
- Claiming an absolute Elo without a calibrated opponent.
- Using the agreement oracle alone to validate MCTS (two engines can
  share the same misconception; test sign/symmetry directly).

## Expected outputs
- The MCTS engine (search + playout policies + engine factory).
- `results/mcts_results.json` — throughput, time/move, tuning matches.
- Tournament results in the match harness format (per-game logs).

## Resource considerations
- CPU-bound. Measured: uniform 1000 sims 0.064 s/move on the empty
  board (0.042 s mid-game); tactical 1000 sims 0.243 s/move (0.080 s
  mid-game). A 100-game match vs greedy takes ~10–20 s; vs a
  depth-4 search engine, a few minutes. Plan match time before
  running it.
- RAM: one tree node is ~496 bytes with __slots__ (measured, 100k
  nodes). A 4000-sim search builds ~4000 nodes (~2 MB). The tree is
  discarded after each move; do not carry it across moves unless you
  measure the reuse benefit.
- No GPU, no Docker. Single-threaded unless the architecture
  explicitly approves multithreading.

## Validation procedure
- The Test Engineering Specialist re-runs the suite: determinism,
  immediate-win, immediate-block, visit accounting, symmetry, and the
  terminal-playout regression test must all pass.
- The Performance Benchmark Specialist independently re-runs the
  tuning matches and confirms the Elo numbers reproduce within noise.
- The Independent Competition Judge re-scores the engine with the
  tournament harness at n=100 before any strength claim is published.

## Verified findings — time-matched comparisons

- **Compare at equal TIME, not equal sims.** MCTS-T1000 vs depth-4
  search looked close (+70 Elo) only because MCTS used 2x the
  search's time (0.243 vs 0.121 s/move). At equal wall-clock
  (63 ms/move, S4's measured mean): search beats tactical MCTS by
  +225 Elo [142, 308] and uniform MCTS by +200 Elo [120, 280].
  Report both engines' actual in-match mean time/move; a fixed
  budget on one side vs position-dependent time on the other leaves
  a ~25% residual bias — state it and bound it (here: MCTS-T with
  2x time still lost by 70, so the residual cannot explain 200+).
- **Tactical playouts are a time artifact, not a strength artifact.**
  At equal sims tactical beat uniform by ~147 Elo ; at equal
  time the difference is ~0 (CIs overlap). Tactical playouts cost
  3.8x per simulation — the information per simulation does not pay
  for itself once the clock is equal.
- **More simulations is not automatically better.** Uniform MCTS at
  ~1,900 sims/move scored exactly the same as at 1,000 sims (76/100
  vs depth-4 search). Do not buy strength with sims alone; measure
  the Elo curve vs sims before scaling a budget.
- **Time-budgeted MCTS is not bit-reproducible.** Sims vary with
  machine timing; seeds fix the RNG stream, the clock fixes the sim
  count. Report sims/move (mean + median) alongside the Elo number.

## Verified findings — scaling and colour-split experiments

- At equal time (63 ms/move) alpha-beta depth 4 beats MCTS-T by
  ~225 Elo; at 500 ms/move iterative deepening (median depth 6)
  leads by only ~53 Elo (CI includes 0). MCTS scales better with
  time; search is far more time-efficient. At equal time, tactical
  playouts buy ~nothing vs uniform ; at equal sims tactical was
  worth ~147 Elo  — the playout-policy advantage is a time
  artifact. For a time-limited competition engine, search is the
  better choice; MCTS is viable only at large per-move budgets.
- Colour dominates: in the colour-split matches X won 51–53 of 100
  games and O won 1–10. Always report the colour split with the
  Elo number.
