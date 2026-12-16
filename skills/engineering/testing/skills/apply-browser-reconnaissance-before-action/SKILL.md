---
name: apply-browser-reconnaissance-before-action
description: Use when an AI agent or engineer is scripting a browser (Playwright, Puppeteer, Selenium) against a web app to test, verify, or automate it, and scripts fail because selectors were guessed from source code, elements are queried before the client-side app has rendered, or the server wasn't up yet — producing timeouts, "element not found", and flaky results.
source: Playwright documentation — Auto-waiting, Locators, Best Practices, and page.waitForLoadState (playwright.dev); Testing Library, "Guiding Principles" and query priority (testing-library.com); W3C WAI-ARIA 1.2 (roles and accessible names); anthropics/skills webapp-testing (Apache-2.0)
tags: [browser-automation, playwright, e2e-testing, selectors, flaky-tests, ai-agents, web-testing]
related: [apply-page-object-pattern, fix-flaky-test, run-qa-fix-loop, diagnose-frontend-bug-with-devtools, design-test-strategy]
---

# Apply Browser Reconnaissance Before Action

Before acting on a dynamic page, get the app running, wait until it is actually ready, observe the rendered page (screenshot, accessibility tree, DOM), and only then act with selectors discovered from what rendered — preferring role and text locators over guessed CSS.

## Why This Is Best Practice

**Adopted by:** Playwright's docs recommend user-facing locators (role, label, text) and auto-waiting/web-first assertions over manual sleeps; Testing Library's query priority puts accessible roles first. Browser-driving agents (Playwright MCP, Anthropic's webapp-testing skill) work from snapshots of the rendered page for the same reason.
**Impact:** In modern SPAs the source HTML is not what the user sees — components render after JavaScript and data load. Selectors inferred from source files or memory miss, and acting before readiness is a leading cause of flaky end-to-end tests.
**Why best:** Fixed `sleep` calls are slow and still race; brittle CSS paths break on every refactor. Observing first and acting on accessible, user-visible handles makes scripts both correct on the first run and resilient to markup changes.

Sources: Playwright docs (auto-waiting, locators, best practices, waitForLoadState); Testing Library guiding principles; WAI-ARIA 1.2; anthropics/skills webapp-testing

## Steps

### 1. Classify the target

- **Static HTML file:** read the file to find selectors, open via `file://`, act. If it turns out to load content dynamically, treat it as dynamic.
- **Dynamic app:** continue below.

### 2. Make sure the server is up

Start backend and frontend if needed and wait for their ports to accept connections before launching the browser — a helper that starts servers, waits on ports, runs the script, and tears down avoids half-started runs. Run the browser headless in automation.

### 3. Wait for real readiness

Navigate, then wait for a condition that means "ready" for this page: a key element visible, a heading present, a loading spinner gone. Locator auto-waiting and web-first assertions (`expect(locator).toBeVisible()`) are preferred in tests. `networkidle` can serve as a coarse reconnaissance wait for exploratory scripts, but Playwright discourages it for tests — apps with polling or websockets never go idle.

### 4. Observe the rendered state

Take a full-page screenshot, the accessibility snapshot, or enumerate interactive elements (buttons, links, inputs with their roles and names). Capture console errors and failed requests at the same time.

### 5. Choose selectors from what rendered

Priority: role + accessible name (`getByRole('button', { name: 'Save changes' })`) → label → placeholder/text → test IDs → CSS/XPath as last resort. Avoid positional and auto-generated class selectors.

### 6. Act, then verify the effect

Perform the action and assert the visible outcome (toast text, URL change, new row). Re-observe after navigation or large state changes; don't reuse stale assumptions.

### 7. Clean up

Close the browser and stop servers you started; save screenshots and logs as evidence for failures.

## Rules

- Never query a dynamic page before it is ready.
- Selectors come from the rendered page, not from guessing at source.
- Prefer role and accessible-name locators.
- Replace fixed sleeps with condition waits.
- Verify each action's visible effect.
- Capture console and network errors alongside screenshots.

## Examples

**Guessed selector:** Agent reads `LoginForm.tsx`, scripts `page.click('#submit-btn')` — times out; the component renders `<button>Sign in</button>` without that ID. Reconnaissance lists buttons; `getByRole('button', { name: 'Sign in' })` works and survives future refactors.

**Premature query:** Script counts table rows right after `goto` and finds 0. Waiting for `getByRole('row').nth(1)` to be visible yields 25 rows. The intermittent failure in CI disappears.

**Multi-server app:** Tests failed with connection refused because the API on :3000 started after the Vite server on :5173. A wrapper that waits on both ports before running the script fixes it.

## Common Mistakes

- **Inspecting the DOM before JavaScript renders it.**
- **`wait_for_timeout(5000)`** as the readiness strategy.
- **Copying CSS paths from devtools** that break on the next style change.
- **Relying on `networkidle` in tests** for apps that poll.
- **Ignoring console errors** that explain the failure.
- **Leaving servers or browsers running** after the script.

## When NOT to Use

- Structuring a long-lived E2E suite — combine with `apply-page-object-pattern` and `design-test-strategy`.
- Diagnosing a known flaky test's root cause — use `fix-flaky-test`.
- Pure API testing with no browser involved.
