---
name: write-web-e2e-test
description: Use when writing or updating browser end-to-end or component tests (Cypress, Playwright, WebdriverIO) — tests use fixed sleeps, select elements by CSS classes or DOM position, log in through the UI before every test, depend on other tests' state, or assert nothing beyond "page loaded".
source: Cypress documentation, "Best Practices" — selecting elements, unnecessary waiting, organizing tests, logging in (docs.cypress.io/app/core-concepts/best-practices); Playwright documentation, "Best Practices" and "Locators" (playwright.dev); Testing Library, "Guiding Principles" and query priority (testing-library.com); cypress-io/ai-toolkit cypress-author (MIT)
tags: [e2e-testing, cypress, playwright, browser-testing, selectors, test-reliability]
related: [fix-flaky-test, apply-page-object-pattern, design-e2e-test-data-isolation, design-test-pyramid, write-integration-test, design-visual-regression-testing]
---

# Write Web E2E Test

Write browser tests that read as user behavior, locate elements by stable test attributes or accessible roles, set up state through APIs instead of the UI, wait on observable events rather than time, and run independently in any order.

## Why This Is Best Practice

**Adopted by:** Cypress's and Playwright's official best-practice guides, and Testing Library's guiding principles, converge on the same rules: dedicated test selectors or role-based locators, no arbitrary waits, programmatic login and seeding, and isolated tests. Cypress's official authoring skill enforces them.
**Impact:** Fixed sleeps make suites both slow and flaky; class- and structure-based selectors break on every styling change; UI-driven setup multiplies runtime and couples every test to the login page; order-dependent tests fail randomly under parallelization. Teams then stop trusting and start skipping E2E failures.
**Why best:** Tests that assert on what users see and do, with deterministic setup and event-based waiting, fail only when behavior breaks — which is the only reason an expensive E2E test should fail.

Sources: docs.cypress.io Best Practices; playwright.dev Best Practices and Locators; testing-library.com Guiding Principles; cypress-io/ai-toolkit cypress-author

## Steps

### 1. Learn the project's conventions first

Find the config (`cypress.config.*`, `playwright.config.*`), support files, custom commands, fixtures, and one to three existing specs closest to the feature. Match the language (TS/JS), style, and helpers. Extend an existing spec for the same area before creating a new file.

### 2. Define the behavior under test

Write titles as user action → expected result: "submits valid address → shows order confirmation". One scenario per test; several assertions in one test are fine when they describe one flow.

### 3. Set up state programmatically

- Log in via API request, session caching (`cy.session`, Playwright `storageState`), or a token — not through the login form, unless the login form is what you are testing.
- Seed data through API calls, tasks, or database fixtures.
- Reset state before each test rather than cleaning up after, so a crashed test cannot poison the next.

### 4. Select elements robustly

Priority: the project's configured selector strategy → dedicated test attributes (`data-cy`, `data-testid`) or role + accessible name (`getByRole('button', { name: 'Save' })`) → visible text for content assertions → `id`/`name`. Avoid CSS classes, `nth-child`, and generated attributes. If no good selector exists, add a `data-testid` to the component.

### 5. Wait on events, not time

Never `cy.wait(5000)` or `page.waitForTimeout`. Rely on retrying assertions (`should('be.visible')`, `expect(locator).toHaveText()`), alias and wait for network calls (`cy.intercept` + `cy.wait('@save')`, `page.waitForResponse`), and raise per-assertion timeouts only for known slow transitions.

### 6. Control the network where it helps

Stub third-party services, payment providers, and nondeterministic endpoints. Keep at least one un-stubbed happy-path test per critical flow so contract drift is caught.

### 7. Assert outcomes explicitly

Assert the user-visible result (confirmation text, URL, updated list item) and, where relevant, the request payload. Do not stop at "no error thrown".

### 8. Prove isolation

Run the new test alone, in a shuffled or parallel run, and several times in a row. It must pass every time.

## Rules

- NEVER use fixed-duration waits.
- NEVER depend on state left by another test.
- NEVER select by styling classes or DOM structure when a test attribute or role is available.
- ALWAYS set up auth and data via API or session, not the UI (except when testing that UI).
- In Cypress, never assign command results to variables — use aliases or `.then()`.

## Examples

**Flaky checkout:** `cy.get('.btn-primary').click(); cy.wait(3000); cy.get('.alert').should('exist')`. Rewritten: `cy.intercept('POST', '/api/orders').as('order'); cy.get('[data-cy=place-order]').click(); cy.wait('@order').its('response.statusCode').should('eq', 201); cy.contains('[data-cy=confirmation]', 'Order #').should('be.visible')`.

**Slow suite:** Forty specs each logged in through the form. Session caching via an API login cut per-test setup to a cookie restore, and only `login.cy.ts` exercises the form.

**Playwright locator:** `page.locator('div > ul li:nth-child(3) button')` → `page.getByRole('listitem').filter({ hasText: 'Invoice 1042' }).getByRole('button', { name: 'Download' })`.

## Common Mistakes

- **Testing implementation details** (component state, CSS) instead of user-visible behavior.
- **Cleaning up in `after` hooks** that never run when a test crashes.
- **Many tiny tests** that each pay full setup cost for one assertion.
- **Stubbing everything**, so the suite never touches the real backend.
- **Ignoring the framework version** and using APIs the project's version lacks.

## When NOT to Use

- Diagnosing an existing intermittent failure — use `fix-flaky-test`.
- Deciding how much to test at the E2E level vs unit or integration — use `design-test-pyramid`.
- Native mobile UI tests — use `write-mobile-ui-test`.
