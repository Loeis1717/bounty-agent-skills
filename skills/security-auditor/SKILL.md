---
name: security-auditor
description: Audit a bounty entry for security defects — secrets, unsafe input handling, dependency risks, and data exposure — before it is published or submitted. Use before any repo is made public and before submission. Produces a security audit report with findings by severity and the exact fix for each.
---

# Security Auditor

## Purpose
Find the security defects in an entry **before the judges or the public do** — leaked secrets, unsafe input handling, vulnerable dependencies, and data that should never leave the machine. A single leaked API key can disqualify an entry; a single unsafe `eval` on user input is a vulnerability in front of judges. This skill is a first-pass audit, not proof of safety.

## Activation conditions
- Before any repo is made public or any entry is submitted — always.
- After a dependency is added or changed.
- After any code handles untrusted input (user input, file input, network data, bounty-provided data).

## Inputs
- The entry's repo (full file list).
- The dependency list (with versions and licences).
- The requirements register (any security-related criteria).
- Tools: Semgrep and/or gitleaks if installed; Python stdlib otherwise. If the tools are not installed, the audit is manual and must be labelled as such.

## Execution procedure
1. **Scan for secrets first.** Search the repo for API keys, tokens, passwords, private keys, wallet phrases, and high-entropy strings. If gitleaks is installed, run `gitleaks dir .` and record the output. If it is not installed, run a manual grep for common patterns (`api_key`, `token`, `password`, `secret`, `BEGIN PRIVATE KEY`, `mnemonic`, `seed phrase`) and record that the scan was manual. **Any finding is a blocker** — the secret is removed, the file is rewritten, and the git history is checked (a secret in history is still a leak).
2. **Run static analysis if available.** If Semgrep is installed, run `semgrep scan --config auto` and record the findings. If it is not installed, do a manual review of the highest-risk areas (below) and record that the analysis was manual. Remember: Semgrep Community Edition is single-function/file scoped — it misses cross-file issues, so a clean Semgrep run is not proof of safety.
3. **Review the highest-risk areas manually, in order:**
   - **Input handling:** every place untrusted input is parsed, evaluated, or executed. `eval`, `exec`, `os.system`, `subprocess` with `shell=True`, and deserialisation of untrusted data (`pickle.loads`, `yaml.load` without a safe loader) are findings until proven safe.
   - **File handling:** path traversal (user input used as a file path), arbitrary file read/write, and symlink following.
   - **Dependencies:** every dependency's licence and known vulnerabilities. A dependency with a known CVE is a finding. A dependency whose licence is unclear is a finding (see the KACTL lesson).
   - **Data exposure:** what data leaves the machine (logs, error messages, transcripts, API calls). Error messages must not leak paths, keys, or internal state.
   - **Licence hygiene:** no GPL code copied into a submission that must be permissively licensed; no code with an unverified licence.
4. **Classify every finding by severity:** Critical (blocks submission — secrets, code execution, data leak), High (must fix before submission), Medium (fix if time allows), Low (note for later).
5. **For each finding, write the exact fix** (file, line, what to change) — not "fix the security issue".
6. **Re-audit after fixes.** A fix that is not re-checked is not a fix.

## Decision framework
- **A secret in the repo blocks submission.** No exceptions, no "it is only a test key". Test keys are secrets too.
- **A clean automated scan is not proof of safety.** Automated tools miss cross-file issues and logic flaws. Manual review of the high-risk areas is mandatory.
- **If a dependency cannot be verified (licence or vulnerability), it is not used.** Find an alternative or re-implement.
- **The strictest interpretation wins.** If it is unclear whether a piece of data is sensitive, treat it as sensitive.
- **Never audit your own code alone.** The auditor reviews the implementer's code; the implementer does not audit their own work.

## Required evidence
- The secret-scan output (gitleaks or manual grep) with the command and the result.
- The static-analysis output (Semgrep or "manual review" label) with the result.
- The findings list: severity, file, line, description, exact fix, re-audit result.
- The dependency list with licences and a vulnerability note per dependency.

## Failure conditions
- Submitting or publishing without a security audit.
- A secret found and not removed (including from git history).
- `eval`/`exec`/`shell=True`/unsafe deserialisation on untrusted input, unaddressed.
- A dependency with an unknown licence or a known CVE, used anyway.
- Presenting a clean automated scan as proof of safety.
- The implementer auditing their own code with no independent review.

## Expected outputs
- `security/<bounty-slug>-security-audit-<date>.md` — scan outputs, findings by severity with exact fixes, dependency list with licences, re-audit result, and the gate decision (pass/block).

## Resource considerations
- Audits are read-only analysis plus light tool runs. Fits the environment.
- If Semgrep/gitleaks are not installed, the audit is manual and must be labelled as such — a manual audit is honest, an unlabelled one is not.

## Validation procedure
- The Submission Compliance Reviewer re-runs the secret scan independently and confirms zero findings.
- The Independent Competition Judge confirms every Critical and High finding has a fix and a re-audit recorded.
- A Critical finding without a fix blocks submission. The gate is not waivable.

## Appendix — Adversarial findings (verified by probing)

Input-validation traps found by adversarial probing of agent-written
code. Check for these in every audit — they are the class of bug that
automated scans miss:

- **Bare string where a list is expected.** Iterating a `str` yields
  characters, so a single string value can silently pass a list check
  character by character. Fix: normalise a bare string to a
  one-element list before iterating. Test with a string input for
  every list-typed field.
- **NaN / infinity defeat numeric comparisons.** `NaN > 0` is False,
  `NaN < 0` is False, so non-finite amounts can slip past budget and
  approval gates. Fix: reject non-finite numbers (`math.isfinite`)
  wherever a boundary is enforced. Test every numeric boundary with
  NaN, ±inf, -0, and a string.
- **Fail-open error handling on the safety mechanism itself.** A
  corrupt idempotency/approval store must not be silently discarded,
  or completed jobs re-execute. Fix: fail closed on corruption of any
  safety store and require deliberate repair.
- **Pattern drift across copies.** If the same secret-detection
  patterns exist in several places, they drift. Fix the instance,
  then add a drift-guard test that fails loudly when copies disagree.
- **Timeout is not termination.** A daemon-thread timeout abandons
  the result but the runaway keeps consuming resources. Do not present
  a timeout as containment; killable execution needs a subprocess.
- **Tests that depend on a shared temp directory are not
  reproducible.** Fixtures can be wiped between runs, and sibling
  tests can pass vacuously on a missing fixture. Build fixtures in a
  fresh temporary directory; assert fixtures are non-empty before
  asserting about them.
- **Approval records can be fabricable in-process.** If the agent can
  call the function that records approval, the gate is a policy
  control, not a technical one — verify the approval's provenance
  (an actual account-holder message), not just its shape.

## Verified findings — secret-detector agreement

- Pin secret-pattern agreement by BEHAVIOR (probe corpus), not by
  regex text: two patterns can be different strings for the same
  language, and only verdicts on probes catch drift. Probe edge cases
  such as key-prefix charsets, PEM header variants, and word-boundary
  behaviour for common token prefixes.
- Detector-recall policy: word boundaries on every token pattern (a
  longer token containing a prefix must not match spuriously), and
  accept the documented charset as a superset where formats vary.
- A threshold difference between two detectors (e.g. generic
  assignment length) should be pinned as a documented divergence in
  the guard test — visible, not silently unified or silently drifted.
- Never write literal secret-shaped strings in a test file: the
  whole-tree scan flags them. Construct probes by concatenation
  (prefix + repeated character) instead.
