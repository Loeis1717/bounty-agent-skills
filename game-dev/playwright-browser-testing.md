# Playwright Browser Testing

**Example pattern:** a Puppeteer test (`test.mjs`) that loads
the game, asserts rendering/gameplay/goals/clock/end, and captures 4 screenshots — all
against headless Chromium.

## Pattern

- **Launch headless Chromium; use pipe transport if the browser has no network:**
  `puppeteer.launch({ executablePath: '<path-to-chromium>',
  pipe: true, args: ['--no-sandbox', '--disable-dev-shm-usage', '--disable-gpu'] })`.
  `pipe: true` avoids the default `--remote-debugging-port` (a TCP socket),
  which is unreachable in network-isolated environments.
- **Load with `setContent`, not a URL:** `file://` and localhost URLs may be unreachable
  from a network-isolated browser. Read `index.html` + `game.js` + `style.css` in Node,
  inline the CSS/JS into the HTML string, and pass the whole thing to
  `page.setContent(html, { waitUntil: 'load' })`.
- **Catch errors two ways:** `page.on('pageerror')` for uncaught exceptions and
  `page.on('console')` filtered to `type() === 'error'`. Assert the error list is empty
  at the start *and* at the end of the run.
- **Assert with real input:** `page.keyboard.down('ArrowRight')` + a wait, then compare
  the active player's x before/after. Real key events exercise the real listener.
- **Stage state through the debug surface:** `page.evaluate(() => window.__game.setBall
  (905, 330, 400, 0))` puts the ball in the goal mouth; the game scores itself. Never
  fake a screenshot by drawing outside the game.

## Pitfalls

- **State gates bite tests:** the game spends its first 1.2 s in `kickoff`, where input
  is ignored. A keyboard test that doesn't call `startPlay()` first "fails" with the
  input working perfectly. Stage the state, then act.
- **Auto-switch changes the subject:** the controlled player can switch mid-test when
  the ball moves. Park the ball next to the player under test before asserting movement.
- **Puppeteer vs Playwright naming:** this repo uses `puppeteer-core` (use an already-installed Chromium; no download). Whether the driver is Playwright or Puppeteer, the
  technique (CDP, `page.evaluate`, `page.screenshot`) is the same; only the driver
  differs. Don't `npm install puppeteer` (full) — it would try to download Chromium.

## Code pointers

- `test.mjs` (whole file), `package.json` (`puppeteer-core`).
