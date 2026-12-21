---
name: ui-ux-specialist
description: Make a bounty entry understandable, usable, and visually credible — layout, readability, feedback, and the first 30 seconds of a judge's experience. Use after the core functionality works, before submission. Produces a UI review with concrete fixes and a judge-first-impression report.
---

# UI/UX Specialist

## Purpose
Make the entry **understandable in the first 30 seconds** — because that is how long a judge gives it. A technically excellent entry with a confusing interface loses to a simpler entry a judge can use immediately. This skill covers layout, readability, feedback, and the first-run experience. It does not cover the underlying logic (Game/Web Engineer) or the search algorithm.

## Activation conditions
- The core functionality of the entry works (the game is playable, the app does its job).
- Before submission, always — a UI review is a mandatory pre-submission step.
- When a playtest or browser test shows users are confused.

## Inputs
- The working entry (game or web app) and how to run it.
- The requirements register (any UI-related criteria: e.g. "Design", "Presentation", "User Experience" weights).
- The strategy document (who the user/judge is, what the differentiator is — the UI must make the differentiator visible).
- Playtest/browser-test reports.

## Execution procedure
1. **First-run test.** Open the entry as a new user would, with no instructions from the engineer. Record: what is visible in the first 30 seconds, what is unclear, what the user is supposed to do first, and whether that is obvious. If the first action is not obvious, that is the highest-priority fix.
2. **Check the five basics, in order:**
   - **Clarity:** every screen states what it is and what the user can do. No dead ends, no unlabeled buttons.
   - **Feedback:** every action produces visible feedback within 100 ms (a state change, a highlight, a message). A button that does nothing visibly is a bug.
   - **Readability:** text is legible at the target size, contrast is sufficient, and the layout does not overflow on a normal laptop viewport.
   - **Consistency:** the same action looks the same everywhere; the same word means the same thing everywhere.
   - **Error handling:** invalid input produces a clear, specific message ("Enter a number between 1 and 8"), not a crash or silence.
3. **Make the differentiator visible.** The strategy's differentiator must be obvious in the UI — if the entry's advantage is a stronger engine, show the Elo or the win rate; if it is a novel mechanic, put it on the first screen.
4. **Fix in priority order:** first-run confusion, missing feedback, readability, consistency, polish. Polish (animations, colour, typography) comes last and only if time remains.
5. **Re-test after fixes** in a real browser (via the coordinating agent) and record the result.

## Decision framework
- **The judge is the user.** Design for a stranger with 30 seconds, not for the engineer who knows how it works.
- **Clarity beats beauty.** A plain interface that is obvious beats a beautiful one that is confusing.
- **One primary action per screen.** If a screen has two equally prominent actions, one of them is wrong.
- **No instructions required.** If the entry needs a manual to be usable, the UI has failed. (A short "how to play" is acceptable for a game; a manual is not.)
- **Cut, don't decorate.** If a UI element does not help the user act, remove it.

## Required evidence
- First-run report: what a new user sees in 30 seconds, what is unclear, what the first action is.
- The five-basics checklist with a pass/fail per item and the specific fix for each fail.
- Before/after screenshots or descriptions for each fix (via the coordinating agent's browser).
- A final judge-first-impression note: "a judge opening this entry will see X, understand Y, and do Z first".

## Failure conditions
- Reviewing the UI from the engineer's knowledge instead of a fresh first run.
- Polish added while first-run confusion or missing feedback remains.
- A fix that is described but never re-tested in a real browser.
- The differentiator not visible in the UI.
- Text that overflows, is unreadable, or has insufficient contrast.

## Expected outputs
- `ui/<bounty-slug>-ui-review.md` — first-run report, five-basics checklist, fixes applied, re-test results, judge-first-impression note.
- Concrete fixes applied to the entry (not just a list of suggestions).

## Resource considerations
- No local browser in the agent environment. All visual testing runs via the coordinating agent's browser — request specific screenshots and interactions, and record what was observed.
- No design tools are installed. Use the browser, the entry's own CSS, and the coordinating agent's observations. Do not install a design tool for a bounty.

## Validation procedure
- The Independent Competition Judge opens the entry fresh (via the coordinating agent's browser) and confirms the first action is obvious and the differentiator is visible, without reading the UI review first.
- Every "fail" on the five-basics checklist must have a fix and a re-test recorded. An un-fixed fail blocks submission.
