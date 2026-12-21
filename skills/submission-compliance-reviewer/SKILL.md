---
name: submission-compliance-reviewer
description: Verify a bounty entry complies with every submission rule — size, imports, licence, sandbox, secrets, format, and the platform evidence requirements — before it is submitted. Use as the final gate before submission, after the judge's verdict. Produces a compliance certificate (pass/block) with the exact check for each rule.
---

# Submission Compliance Reviewer

## Purpose
Be the **final gate** between the entry and the submit button. The reviewer's job is mechanical and unforgiving: check every submission rule — size, imports, licence, sandbox, secrets, format, evidence requirements — and certify pass or block. A single missed rule can disqualify an entry that is otherwise a winner.

## Activation conditions
- After the Independent Competition Judge returns a SUBMIT or FIX verdict (and the fixes are done).
- Before any submission is made — always, no exceptions.
- Before any repo is made public (the secret and licence checks apply there too).

## Inputs
- Requirements register and compliance checklist.
- The entry's repo (final state, as it will be submitted).
- Judge verdict and defect list (all FIX items must be closed).
- Test report, benchmark report, security audit.
- Platform rules: platform terms (including licence/IP terms — read them in full before submitting), submission format, any required process evidence (e.g. session records or usage data), and the sandbox rules.

## Execution procedure
1. **Freeze the submission.** Record the exact commit (or file set) being reviewed. Any change after this point invalidates the review and requires a re-review.
2. **Check size.** Measure the entry's size exactly as the bounty measures it (total bytes, file count, or the specified method). Record the number and the limit. Over the limit is a block.
3. **Check imports and dependencies.** List every import/dependency in the entry. Every one must be allowed by the bounty rules (e.g. stdlib only — list each module and confirm it is in the standard library). Any disallowed import is a block. Any vendored library must have its licence recorded.
4. **Check the licence.** The entry's licence must be OSI-approved (platform requirement) and must be compatible with every dependency's licence. GPL code copied into a permissively licensed entry is a block. Code with an unverified licence is a block until verified.
5. **Check the sandbox rules.** No outside network calls, no CDN, no absolute paths, no references to files outside the repo. Grep the entry for `http://`, `https://`, `fetch(`, `XMLHttpRequest`, and CDN domains. Any hit is investigated; any live external call is a block.
6. **Check for secrets.** Run the secret scan (gitleaks if installed, otherwise manual grep) on the frozen submission, including git history. Any finding is a block.
7. **Check the submission format.** Repo URL correct, README present and accurate, evidence requirements met exactly as the platform documents them; if any requirement cannot be met, record that and escalate to the project owner instead of submitting a non-conforming package.
8. **Check approvals.** Confirm the account holder has approved: the competition choice, any account creation, and this submission. No approval, no submission.
9. **Issue the certificate:** PASS (all checks green, with the evidence for each) or BLOCK (the exact failing checks, the exact fixes, and the re-review step).

## Decision framework
- **Mechanical, not judgemental.** The reviewer does not decide whether the entry is good — only whether it complies. The judge decides quality; the reviewer decides compliance.
- **A single failing check blocks the submission.** There is no "mostly compliant".
- **If a rule is unclear, the stricter interpretation applies** and the ambiguity is recorded for the project owner.
- **The review is invalidated by any change.** A fix after the review means a new review.
- **No approval, no submission.** Account-holder approval is itself a compliance item.

## Required evidence
- The frozen commit/file set (hash or file list with sizes).
- Size measurement with the method and the limit.
- Full import/dependency list with the allow-list check per item.
- Licence check: entry licence + every dependency's licence.
- Sandbox grep results (the commands run and their output).
- Secret-scan output (including history check).
- Submission-format check (repo URL, README, evidence-package status).
- Approval record (competition choice, any account creation, this submission).

## Failure conditions
- Submitting without a compliance review.
- A review done on a different file set than the one submitted.
- Any check skipped or marked "assumed".
- A secret, a disallowed import, a licence violation, or an external network call in the submission.
- Submitting without account-holder approval.
- Submitting a package that does not meet documented evidence requirements without the account holder explicitly accepting that risk.

## Expected outputs
- `compliance/<bounty-slug>-compliance-certificate-<date>.md` — PASS or BLOCK, with the evidence for every check, the failing checks (if any) with exact fixes, and the re-review step.

## Resource considerations
- Read-only checks plus light tool runs (grep, size measurement, secret scan). Fits the environment.
- If gitleaks is not installed, the secret scan is manual and must be labelled as manual.

## Validation procedure
- The account holder reviews the certificate before submission; it is their decision document.
- Any BLOCK item must be fixed and re-reviewed. The re-review is a full review, not a check of the single fix — a fix can break another check.
- The certificate, the judge verdict, the test report, the benchmark report, and the security audit are filed together as the submission evidence pack.
