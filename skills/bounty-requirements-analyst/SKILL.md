---
name: bounty-requirements-analyst
description: Parse a bounty brief into verifiable requirements, constraints, and acceptance criteria. Use when a bounty is selected, before any design or code. Produces a requirements register with explicit must/must-not rules, size and dependency limits, evaluation criteria, and a checklist the judge skill can test against.
---

# Bounty Requirements Analyst

## Purpose
Turn a bounty brief (competition platform page, hackathon rules, or competition spec) into a **requirements register** — a complete, testable list of what the entry must do, must not do, and how it will be judged — before any design or code exists. This skill exists because most failed entries do not fail on engineering; they fail on a requirement nobody wrote down (a 4 KB limit, a stdlib-only rule, a "no outside network" sandbox rule, a licence requirement).

## Activation conditions
- A bounty has been selected and its brief is available (URL or text).
- Before architecture or implementation starts for that bounty.
- Re-activate when the bounty brief changes (deadline, rules, or evaluation criteria updated).

## Inputs
- Bounty brief URL and full text (fetched, not summarised from memory).
- Platform rules that apply to the entry (platform terms, sandbox rules, submission format) — cite the document and version/date.
- Deadline in the bounty timezone **and** local time.
- Any prior requirements register for the same bounty (to diff against).

## Execution procedure
1. **Fetch the brief verbatim.** Read the bounty page and any linked rules. Record the fetch date/time and the URL. Do not work from a remembered summary.
2. **Extract hard constraints first.** For each, record: the exact wording, the source line/section, and the consequence of violating it. Hard constraints include: size limits (e.g. 4 KB), allowed languages and imports (e.g. stdlib only), no-network rules, licence requirements (e.g. OSI-approved), submission format (repo URL, transcript, video), and eligibility (age, country).
3. **Extract evaluation criteria.** List every judging criterion with its weight if given (e.g. Elo mean, UI quality, innovation). If weights are not given, mark them "unstated" — never invent weights.
4. **Extract the baseline and the bar.** If the bounty names a baseline (e.g. "beat the house baseline: a small reference engine under a strict size limit"), record exactly what must be beaten and how it is measured (mean Elo, which match conditions, which time control).
5. **Separate must / should / must-not.** Classify every requirement. "Must-not" is as important as "must": e.g. "must not import non-stdlib modules", "must not call external APIs at runtime".
6. **Identify ambiguities and risks.** List every requirement that is unclear (e.g. "exact cut-off unverified", "build window vs submission deadline"), with the specific question to resolve and where to resolve it (bounty page, platform docs, project-owner decision).
7. **Produce the requirements register** (see Expected outputs) and a **compliance checklist** — one checkable item per requirement, phrased so the Independent Competition Judge can test it later.
8. **Hand off.** Pass the register to the Software Architect and the Competitive Strategy Planner. Do not start designing.

## Decision framework
- **If a constraint is ambiguous and the cost of guessing wrong is disqualification:** choose the stricter interpretation, record the assumption, and flag it for project-owner confirmation.
- **If two requirements conflict:** record the conflict, prefer the one stated in the bounty brief over the one in platform docs, and flag it.
- **If a requirement cannot be verified before submission:** mark it "unverifiable pre-submission" and define the post-submission check.
- **If the brief is missing evaluation criteria entirely:** do not invent them. Record "evaluation criteria not published" and escalate to the Competitive Strategy Planner.

## Required evidence
- Bounty brief URL + fetch timestamp.
- Exact quoted wording for every hard constraint (copy, do not paraphrase, for size/import/licence rules).
- Deadline in both the bounty timezone and local time, with the conversion shown.
- The requirements register file itself, versioned (v1, v2…) with a changelog when the brief changes.

## Failure conditions
- Working from a remembered or second-hand summary of the brief instead of the fetched text.
- Any hard constraint (size, imports, licence, network) missing from the register.
- Invented evaluation weights or invented deadlines.
- Producing a design or code before the register exists.
- Treating a reviewer's comment or a forum post as a requirement — only the brief and linked official rules count.

## Expected outputs
- `requirements/<bounty-slug>-requirements.md` — the register: hard constraints (quoted), evaluation criteria, baseline/bar, must/should/must-not, ambiguities with resolution questions.
- `requirements/<bounty-slug>-compliance-checklist.md` — one checkable item per requirement, with a pass/fail column for the Judge skill.
- A short handoff note to Architect + Strategy Planner listing the top 3 risks.

## Resource considerations
- Read-only work. No installs, no code execution. Lightweight, read-only work.
- One web fetch of the bounty page; re-fetch only when the brief is suspected to have changed.

## Validation procedure
- The Independent Competition Judge re-reads the brief independently and checks the register for missing constraints. Any miss is a defect in this skill's output, not in the brief.
- Every hard constraint in the register must trace to a quoted line in the brief or linked rules. No quote, no constraint.
