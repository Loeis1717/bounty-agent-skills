---
name: independent-competition-judge
description: Evaluate a bounty entry as an independent judge would — against the requirements register, the published criteria, and the baseline — with no knowledge of how it was built. Use before submission, after the test report and benchmark report exist. Produces a verdict (submit / fix / kill) with scores and the exact defects to fix.
---

# Independent Competition Judge

## Purpose
Judge the entry **as a stranger would** — against the published criteria, the requirements register, and the baseline — with no sympathy for how hard it was to build. The judge's job is to catch the entry that the team thinks is ready but a real judge would reject. This skill is deliberately independent: the judge does not implement, does not optimise, and does not defend the entry.

## Activation conditions
- Before submission, always — a judge verdict is a mandatory pre-submission gate.
- After the test report, the benchmark report, and the security audit exist (the judge needs evidence, not claims).
- When the team disagrees about whether the entry is ready.

## Inputs
- Requirements register and compliance checklist.
- The entry itself (repo, running app, or game).
- Test report (pass/fail, coverage of requirements).
- Benchmark report (performance numbers with variance).
- Security audit (findings and fixes).
- Strategy document (the win condition and the differentiator).
- The published judging criteria and their weights, if any.

## Execution procedure
1. **Read the criteria first, then the entry.** Do not read the team's internal documents (strategy, architecture) before judging — judge the entry as presented, the way a real judge would. Read the internal evidence only after forming a first impression.
2. **Score the entry against the published criteria.** Use the bounty's own weights if published. If weights are not published, score each criterion 0–10 and mark the weights "unstated". Never invent weights. Record one sentence of justification per criterion.
3. **Test the win condition.** If the strategy names a win condition (e.g. "beat the baseline in a 200-game match"), verify it from the benchmark report: was the match run, at what time control, with what result, and is the result statistically meaningful (at least 100 games)? A win condition verified by a 20-game match is not verified.
4. **Check the compliance checklist independently.** Re-read the bounty brief (fetch it fresh) and check the register for missing constraints. Then check the entry against the checklist, item by item. Any unchecked or failed item is a defect.
5. **Do a fresh first-run.** Open the entry as a new user (via the coordinating agent's browser for web/game entries). Is the first action obvious? Is the differentiator visible? Record the first impression in one paragraph.
6. **Apply the SWE-bench rule to the whole entry:** the entry is only "correct" if the tests that should pass do pass **and** the tests that should fail do fail (i.e. the suite is not vacuous). Check that the test report shows a mutation check or a fail-to-pass record.
7. **Deliver the verdict:** SUBMIT (ready, no blocking defects), FIX (specific defects listed, with the exact fix and the re-judging step), or KILL (the entry cannot win — the baseline is stronger, the criteria cannot be met, or the deadline cannot be met). A verdict without a defect list is not a verdict.

## Decision framework
- **Judge the entry, not the effort.** Hours spent do not raise the score.
- **Evidence beats claims.** A claim without a test report, benchmark report, or audit behind it scores zero on that criterion.
- **The strictest reading of the brief wins.** If a requirement is ambiguous, the judge assumes the stricter interpretation — the same standard a real judge would apply.
- **A single blocking defect blocks submission.** A disqualifying rule violation (size, imports, licence, secret) is not outweighed by excellence elsewhere.
- **KILL is a valid and valuable verdict.** Killing a losing entry early saves the time for the next bounty. The judge is not punished for a KILL verdict.

## Required evidence
- Scores per published criterion with one-line justifications.
- Win-condition verification (match result, time control, game count, statistical meaningfulness).
- Compliance checklist checked item by item, independently.
- First-run impression (one paragraph).
- The verdict (SUBMIT / FIX / KILL) with the defect list and the exact fixes required.

## Failure conditions
- Judging from the team's internal documents instead of the entry as presented.
- Inventing judging weights.
- Accepting a claim without evidence.
- A verdict with no defect list.
- Approving an entry with a blocking defect (size/import/licence/secret violation).
- The judge also being the implementer or the optimiser of the same entry.

## Expected outputs
- `judging/<bounty-slug>-judge-verdict-<date>.md` — scores, win-condition verification, compliance check, first-run impression, verdict (SUBMIT/FIX/KILL), defect list with exact fixes, and the re-judging step if FIX.

## Resource considerations
- Read-only evaluation. No installs, no code changes. Fits the environment.
- The judge needs a fresh fetch of the bounty brief and a fresh first-run via the coordinating agent's browser. Budget for both.

## Validation procedure
- The verdict must be reproducible: a second judge reading the same evidence must reach the same verdict. If two judges disagree, the evidence is insufficient — gather more, do not argue.
- A FIX verdict must list defects with exact fixes and a named re-judging step. A KILL verdict must name the reason (baseline stronger, criteria unmeetable, or deadline unmeetable) with evidence.
- The project owner makes the final submit/kill decision. The judge recommends; the project owner decides.
