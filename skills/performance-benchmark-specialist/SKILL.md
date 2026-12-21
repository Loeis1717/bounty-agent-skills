---
name: performance-benchmark-specialist
description: Measure a bounty entry's performance reproducibly — time, memory, nodes/sec, Elo — with a documented methodology and honest numbers. Use when a performance claim needs evidence, after an optimisation, and before submission. Produces a benchmark report with methodology, raw results, and variance.
---

# Performance Benchmark Specialist

## Purpose
Produce **honest, reproducible performance numbers** — the only kind that can be quoted in a submission or used to decide whether an optimisation worked. A single `time` run is not a benchmark. This skill standardises on hyperfine when available, and on a documented stdlib emulation otherwise.

## Activation conditions
- A performance claim needs evidence (a submission, a comparison, an optimisation decision).
- After the Algorithm Optimization Engineer changes the hot path.
- Before submission, if the bounty has a time or size criterion.

## Inputs
- The entry or the component to measure.
- The metric and target from the Algorithm Optimization Engineer (or the strategy).
- The environment baseline: operating system, runtime versions, RAM available, CPU count, GPU availability — recorded at run time.
- hyperfine if installed.

## Execution procedure
1. **Define the benchmark before running it.** What is measured (wall time, CPU time, peak memory, nodes/sec, Elo), on what workload (input size, position set, match conditions), and how many runs. Write this down first — a benchmark defined after seeing the numbers is not a benchmark.
2. **Use hyperfine if installed.** Command form: `hyperfine --runs 10 --warmup 3 --export-markdown results.md '<command>'`. Record the full command, the hyperfine version, and the exported table.
3. **If hyperfine is not installed, emulate it with stdlib and say so.** Python: `timeit` with at least 5 repeats, report mean ± stddev, and record the methodology explicitly ("hyperfine not installed; emulated with timeit, 5 repeats, methodology X"). Never present an emulation as a hyperfine result.
4. **Control the environment.** Run benchmarks sequentially, one at a time, with the machine otherwise idle. Record the system state (RAM available, CPU count) at run time. Do not benchmark while another worker is running — the numbers will be meaningless.
5. **Report variance, not just the mean.** Mean ± stddev, min/max, and the number of runs. If the stddev is large relative to the difference being claimed, the difference is not proven — say so.
6. **For engine strength, run a match.** Engine vs baseline, fixed time control (e.g. 1s/move), at least 200 games, alternating colours. Report wins/draws/losses and the Elo difference. A match of fewer than 100 games is not evidence of superiority — it is a hint.
7. **For memory, measure peak RSS.** `/usr/bin/time -v` (GNU time) or `resource.getrusage` in Python. Record the peak, not the average.
8. **Produce the benchmark report** and hand it to the Algorithm Optimization Engineer and the Independent Competition Judge.

## Decision framework
- **One variable at a time.** Change the code or change the workload, never both in one benchmark.
- **A difference smaller than the noise is not a difference.** If the confidence intervals overlap, the result is "no measurable difference".
- **The workload must match the real use.** Benchmarking on a trivial input and claiming the result generalises is fabrication.
- **Honest numbers beat good numbers.** A slow honest result is useful; a fast dishonest one is a liability in front of judges.
- **Never benchmark on a loaded machine.** If another worker is running, wait or record that the numbers are contaminated.

## Required evidence
- Benchmark definition (metric, workload, run count) written before the run.
- The exact command(s) run and the tool version.
- Raw results: mean ± stddev, min/max, run count.
- System state at run time (RAM, CPU, other workers running or not).
- Match results (for engines): games, W/D/L, Elo difference, time control.

## Failure conditions
- A performance claim with no benchmark behind it.
- A single run presented as a benchmark.
- Reporting a mean without variance.
- Benchmarking while another worker is running, without recording it.
- Presenting a stdlib emulation as a hyperfine result.
- A match of fewer than 100 games presented as proof of superiority.
- Changing code and workload in the same benchmark.

## Expected outputs
- `benchmarks/<bounty-slug>-benchmark-<date>.md` — definition, commands, raw results with variance, system state, match results, and the conclusion ("X is faster by Y% ± Z" or "no measurable difference").

## Resource considerations
- Benchmarks are CPU-bound and must run alone on the machine. A 200-game match at 1s/move takes ~7 minutes; budget for it and do not run it in parallel with other work.
- Memory: the benchmark harness itself must be light. Do not load a large transposition table and a benchmark harness at the same time if RAM is tight — measure peak RSS and record it.
- If hyperfine is not installed, the stdlib emulation is the method, and it must be labelled as such.

## Validation procedure
- The Algorithm Optimization Engineer re-runs the benchmark independently and confirms the numbers reproduce within the reported variance.
- The Independent Competition Judge checks that the workload matches the real use and that the run count is sufficient for the claim.
- Any claim in a submission must trace to a benchmark report. A claim without a report is removed from the submission.
