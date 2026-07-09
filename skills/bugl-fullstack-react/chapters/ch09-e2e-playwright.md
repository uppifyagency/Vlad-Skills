# Chapter 9: Implementing End-to-End Tests Using Playwright

## Core Idea
Use Playwright to drive a real browser against the full running stack (built frontend + in-memory-Mongo backend), writing end-to-end tests that mirror actual user flows, then reuse setup via fixtures and run them in CI.

## Key Concepts
- **Playwright**: Test runner that executes end-to-end tests across Chromium, WebKit, and Firefox, locally or in CI.
- **Headed vs headless**: Headed opens a visible browser window; headless runs the engine in the background (default for CI/Terminal).
- **Fixture**: A test context that provides reusable functions/state on demand; setup and teardown live in one place, composable across files.
- **`page` fixture**: The most essential built-in fixture; controls navigation, element matching, and actions.
- **Trace viewer**: Step-by-step visual replay of a test run, showing app state at each step.
- **Test recorder**: VS Code extension feature that records browser interactions and generates a `.spec.ts` test.
- **Provided on demand**: Playwright only sets up the fixtures a given test actually uses.

## Techniques & Steps
- **Install Playwright**: `npm init playwright@1.17.131` — choose JavaScript, keep `tests` dir, add GitHub Actions workflow, install browsers. Then convert `playwright.config.js` to ESM (`import` + `export default`).
- **Prepare backend for E2E**: Create `backend/src/e2e.js` that runs `globalSetup()` (in-memory Mongo) → `initDatabase()` → `app.listen(PORT)`. Add `"e2e"` npm script.
- **Run backend + frontend together**: Use `concurrently` to run `e2e:client` (build + start prebuilt frontend) and `e2e:server` in parallel. Build (not dev) for performance.
- **Config**: Set `use.baseURL: 'http://localhost:5173'` and a `webServer` block running `npm run e2e`.
- **Record then clean up**: Record a flow, then add unique usernames (`'test' + Date.now()`), `page.waitForURL(...)` after navigation-triggering clicks, and explicit assertions.
- **Write a custom fixture**: Define a class taking `page`, extend `baseTest.extend({ auth: ... })`, and re-export `expect`.

## Code Examples
```js
import { test, expect } from '@playwright/test'

test('has title', async ({ page }) => {
  await page.goto('/')
  await expect(page).toHaveTitle('Full-Stack React Blog')
})
```
- **What it demonstrates**: Basic Playwright test using the `page` fixture, `goto` against `baseURL`, and a web-first assertion.

```js
// tests/fixtures/index.js
import { test as baseTest } from '@playwright/test'
import { AuthFixture } from './AuthFixture.js'

export const test = baseTest.extend({
  auth: async ({ page }, use) => {
    const authFixture = new AuthFixture(page)
    await use(authFixture)
  },
})
export { expect } from '@playwright/test'
```
- **What it demonstrates**: Extending the base test with a custom `auth` fixture providing `signUpAndLogIn()` to all tests.

## Reference Tables / Commands & APIs
- `npm init playwright@<ver>` — install + scaffold
- `npx playwright test` — run all tests (3 browsers)
- `npx playwright test --ui` — UI mode
- `npx playwright show-report` — serve last HTML report
- Built-in fixtures: `page`, `browser`, `browserName`, `context`, `request`
- Locators/actions: `page.goto`, `page.getByRole`, `page.getByLabel`, `.click()`, `.fill()`, `.press()`, `page.waitForURL('**/login')`
- Assertions: `expect(page).toHaveTitle(...)`, `expect(locator).toContainText(...)`, `expect(locator).toBeVisible()`
- CI: install backend deps with `cd backend/ && npm ci`; report uploaded as GitHub Actions artifact (`playwright-report`)

## Anti-patterns
- **Reusing the same username across runs**: The in-memory DB persists across tests, causing collisions — use `Date.now()` or a UUID.
- **Relying on data from another test file**: Files can run in any order; only order within a single file is guaranteed.
- **Running the dev server for E2E**: Slows tests — build and serve instead (or use `reuseExistingServer`).

## Key Takeaways
1. Playwright's API mirrors Jest (`test`, `expect`) but runs in real browser engines.
2. Always `waitForURL` after actions that trigger navigation — recorders don't add this.
3. Prefer `toContainText` over `toHaveText` when the element holds extra surrounding text.
4. Fixtures beat before/after hooks: reusable, composable, on-demand setup/teardown.
5. The recorder generates a draft — you must clean it up and add assertions.

## Connects To
- **Ch 8**: ch9 is copied from ch8; the in-memory Mongo `globalSetup` reuses the Jest test infrastructure.
- **Ch 10**: ch10 copies ch9, continuing the same blog app for stats aggregation.
