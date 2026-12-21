---
name: web-application-engineer
description: Build a web application entry — frontend, backend logic, state, and deployment packaging — from the architecture, within the platform sandbox rules. Use for web-app bounties. Produces a working, self-contained web app plus a deployment checklist.
---

# Web Application Engineer

## Purpose
Build a **working, self-contained web application** that runs in the platform sandbox (or the bounty-specified environment) with no outside network calls, no server dependency the entry cannot provide, and no build step the judges cannot reproduce. The app must work from its own files.

## Activation conditions
- The architecture for a web-app bounty exists and names the stack, the state shape, and the module boundaries.
- A web feature needs implementing or a web bug needs fixing.

## Inputs
- Architecture document (stack, state shape, module boundaries).
- Requirements register (sandbox rules — no outside network, allowed file types, size limits; submission format).
- Strategy document (the differentiator).
- References: Phaser for games embedded in a page; Playwright/Puppeteer for E2E testing where available.

## Execution procedure
1. **Confirm the runtime contract first.** What does the sandbox allow: static files only, or a server? Which file types? Is there a size limit? If the contract is unclear, record the assumption and the stricter interpretation. Build to the stricter interpretation.
2. **Build static-first.** Prefer a static app (HTML + CSS + JS, no build step, no server) unless the architecture explicitly requires a backend. A static app has no deployment failure mode.
3. **Vendor every dependency.** Libraries, fonts, and assets live in the repo. No CDN links, no Google Fonts, no external images. This is a sandbox rule, not a preference.
4. **Keep state explicit.** One state object, one place where it changes, one render function that reads it. No hidden state in the DOM. This makes the app testable and debuggable.
5. **Handle offline and errors.** The app must work with no network. Every fetch (if any) must have a failure path that shows a useful message, not a blank screen.
6. **Test in the real environment.** No local browser exists in the agent environment — test rendering and interaction via the coordinating agent's browser. Test logic (state transitions, validation, calculations) with Node unit tests locally.
7. **Package for submission.** The submission is the repo (or the specified format). Verify: all files present, no absolute paths, no references to files outside the repo, no secrets, no `node_modules` committed unless the rules require it.

## Decision framework
- **Static beats dynamic** unless the bounty requires a server.
- **Vendored beats CDN** always, in a submission.
- **One state object beats scattered state.**
- **If a framework needs a build step, the build step must be reproducible** from the repo alone (locked versions, no network at build time if the sandbox forbids it). If it cannot be reproduced, drop the framework and write vanilla JS.
- **A feature that cannot be tested in this environment is a risk** — record it and get it tested via the coordinating agent's browser before submission.

## Required evidence
- The runtime contract (what the sandbox allows), with its source.
- The vendored dependency list (file, version, licence).
- Node unit-test results for the logic layer.
- A browser test report from the coordinating agent's browser (what was tested, what broke, what was fixed).
- The submission package checklist (all files present, no absolute paths, no secrets).

## Failure conditions
- A CDN or external-network dependency in the submission.
- A build step that cannot be reproduced from the repo alone.
- State scattered across the DOM with no single source of truth.
- No error path for a failed fetch.
- A feature never tested in a real browser.
- Secrets or credentials in the repo.

## Expected outputs
- The working web app (in the entry's repo, per the architecture).
- `deployment/<bounty-slug>-deployment-checklist.md` — runtime contract, vendored deps, test results, package checklist.
- A handoff note to the UI/UX Specialist and the Test Engineering Specialist.

## Resource considerations
- No local browser, no Docker. Logic tests run locally with Node; UI tests run via the coordinating agent's browser.
- Keep the app light: a static app should be well under a few MB total. Large assets are a submission risk.
- Do not install Playwright or download a browser unless the entry genuinely needs it.

## Validation procedure
- The Test Engineering Specialist runs the Node unit tests and confirms the logic layer passes.
- The UI/UX Specialist tests the app in a real browser (via the coordinating agent) and confirms it is usable without instructions.
- The Submission Compliance Reviewer runs the secret scan (gitleaks) and the package checklist, and confirms no external dependency exists.
