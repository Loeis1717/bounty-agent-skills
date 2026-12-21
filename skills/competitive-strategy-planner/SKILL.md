---
name: competitive-strategy-planner
description: Choose which bounty to pursue and how to win it, using the 0–100 scoring model and a competitive analysis of the field. Use after requirements analysis, before committing build time. Produces a strategy document with the chosen approach, the win condition, the time budget, and the kill criteria for abandoning a bounty.
---

# Competitive Strategy Planner

## Purpose
Decide **which bounty to pursue and how to win it** — not just which bounty looks biggest. A large headline prize with many entrants and a long build is often a worse bet than a small prize where where the baseline is a known, beatable engine. This skill applies a 0–100 scoring model ( competitiveness 25, prize attractiveness 20, technical feasibility 20, time/resource efficiency 15, reusability 10, evaluation transparency 10) and turns the score into a concrete plan with a win condition and kill criteria.

## Activation conditions
- After the Bounty Requirements Analyst has produced a requirements register for one or more candidate bounties.
- When comparing two or more bounties for the next build slot.
- When a bounty in progress shows signs of failing (deadline risk, baseline stronger than expected) — re-plan or kill.

## Inputs
- Requirements register(s) from the Bounty Requirements Analyst.
- Opportunity data: prize (cash vs non-cash), submission count if published, deadline, build window.
- Environment constraints: constrained CPU/RAM, possibly no Docker, GPU, or local browser; record exact runtime versions.
- Time available until the deadline, in hours, after subtracting sleep and other commitments.
- The initial screening scores, if available (do not re-score from memory — re-verify prize and deadline first).

## Execution procedure
1. **Re-verify the facts.** Prize amount, cash vs non-cash, deadline (bounty timezone + local time), submission count. If any fact changed since initial screening, update the score — never reuse a stale score.
2. **Score each candidate** on the 0–100 model, one dimension at a time, with a one-line justification per dimension. Do not invent winning probabilities. Record "unknown" where evidence is missing instead of guessing.
3. **Analyse the field.** For each candidate: who is the competition (submission count, visible quality of top entries, baseline strength)? What does the winner need to beat — a named baseline, a judge's taste, or a leaderboard? Name the win condition in one sentence.
4. **Estimate the build cost honestly.** Break the build into: design, core implementation, testing, polish, submission packaging. Estimate each in hours. Multiply the total by 1.5 (planning fallacy buffer). If the buffered estimate exceeds available hours, the bounty is not feasible — say so.
5. **Choose the approach, not just the bounty.** For the chosen bounty, name: the single differentiator (what makes this entry better than the baseline/top entries), the architecture in one paragraph, and what is deliberately NOT built (scope cuts).
6. **Set kill criteria.** Write down, in advance, the conditions under which the build is abandoned (e.g. "if the engine does not beat the baseline in a 200-game match by day 3, stop and pivot"). Kill criteria are decided now, not when sunk cost makes the decision hard.
7. **Produce the strategy document** and hand it to the Software Architect with the requirements register.

## Decision framework
- **Score first, enthusiasm second.** A bounty with a high prize but a low feasibility score does not get chosen because it is exciting.
- **Cash beats non-cash.** A stated prize that is "credits", "exposure", or "swag" scores near zero on prize attractiveness, regardless of the dollar figure quoted.
- **A known, beatable baseline beats an unknown leaderboard.** If the bar is published (e.g. a named engine and a measured Elo), the win is plannable. If the bar is "judges' taste", the win is a lottery.
- **Time is the scarcest resource.** A bounty whose buffered estimate exceeds available hours is rejected, even with a high score.
- **One bounty at a time.** Never split the build across two bounties. The second bounty waits for the first to finish or be killed.

## Required evidence
- Re-verified prize, deadline, and submission count with source URLs and timestamps.
- Per-dimension scores with one-line justifications.
- Build estimate broken into phases, with the 1.5x buffer shown.
- The win condition in one sentence.
- Written kill criteria.

## Failure conditions
- Choosing a bounty on prize size alone.
- Scoring from memory without re-verifying prize/deadline.
- Inventing a winning probability or an expected value.
- No kill criteria written down.
- Committing to two bounties at once.
- A build estimate with no buffer.

## Expected outputs
- `strategy/<bounty-slug>-strategy.md` — scores, field analysis, win condition, approach, scope cuts, build estimate, kill criteria.
- A one-paragraph go/no-go recommendation for the project owner, with the score and the single biggest risk.

## Resource considerations
- Read-only analysis. No installs, no code. Fits the environment trivially.
- Re-verify facts with one web fetch per candidate; do not run a full sweep for every decision.

## Validation procedure
- The Independent Competition Judge re-scores one candidate independently. If the two scores differ by more than 10 points on any dimension, both analysts must reconcile the evidence.
- The kill criteria must be specific enough that a third party could tell whether they have triggered. Vague kill criteria ("if it goes badly") fail validation.
