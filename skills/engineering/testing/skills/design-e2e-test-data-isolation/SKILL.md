---
name: design-e2e-test-data-isolation
description: Use when setting up or restructuring a browser end-to-end suite (Playwright, Cypress, Selenium, WebdriverIO) so tests can run in parallel and in any order — tests share accounts or records, depend on data left by earlier tests, log in through the UI every time, or call real third-party services such as payments and maps.
source: Playwright docs — "Best Practices", "Authentication" (storageState and setup projects), "Fixtures", "Parallelism", "Mock APIs"; Cypress docs — "Best Practices" (state, logging in programmatically); Selenium docs — "Test Practices" (test independence, generating application state); Meszaros, "xUnit Test Patterns" (2007) — Fresh Fixture, Shared Fixture smells; LambdaTest/agent-skills playwright-patterns-skill, selenium-patterns-skill, flaky-test-fixes-skill (MIT)
tags: [e2e-testing, test-isolation, test-data, parallel-testing, playwright, test-fixtures]
related: [fix-flaky-test, apply-page-object-pattern, design-synthetic-test-data, apply-browser-reconnaissance-before-action, design-test-strategy]
---

# Design E2E Test Data Isolation

Make every end-to-end test own its state: a fresh browser context, data created through APIs or fixtures with worker-unique names, authentication reused from a saved session, teardown in fixtures, and network mocks only at third-party boundaries — so the suite runs in parallel, in any order, with the same result.

## Why This Is Best Practice

**Adopted by:** Playwright, Cypress, and Selenium documentation all prescribe isolated tests, programmatic setup instead of UI setup, and reusable authenticated state; Meszaros's *xUnit Test Patterns* names shared mutable fixtures as a primary cause of erratic tests.
**Impact:** Shared accounts and order-dependent data are among the most common causes of flaky E2E suites and block parallel execution, which is the main lever on E2E wall-clock time.
**Why best:** Retrying, serializing the suite, or resetting a shared database between runs treats symptoms; isolation by design removes the coupling, so tests fail only when the product does.

Sources: Playwright docs (best practices, authentication, fixtures, parallelism, mocking); Cypress best practices; Selenium test practices; Meszaros, *xUnit Test Patterns* (2007)

## Steps

### 1. One fresh browser context per test

New context (cookies, storage, cache) per test; never share a `page` or driver across tests. In Selenium, one driver per test held in a thread-local or function-scoped fixture, with `quit()` in a teardown that always runs.

### 2. Authenticate once, reuse the session

Log in through the UI in a single dedicated test of the login flow. For everything else, log in programmatically in a setup step (API call or setup project), save the session state, and load it into each context. Use separate saved states per role (admin, member).

### 3. Create data through APIs or fixtures, not the UI

Each test creates exactly what it needs through the backend API, a seeding endpoint available only in test environments, or direct factories. Driving the UI to create preconditions is slow and makes unrelated tests fail when that UI breaks.

### 4. Make names unique per worker and run

Include the worker index and a run ID or timestamp in created entities (`order-w3-1718203`). Where tenants or accounts are scarce, give each parallel worker its own account or tenant.

### 5. Never edit shared records

Read-only reference data can be shared; anything a test mutates must belong to that test. Two tests updating the same user profile will race under parallelism.

### 6. Clean up in fixture teardown

Put creation and deletion in the same fixture so cleanup runs even on failure; don't depend on `afterAll` in a spec file or on a later test. Prefer environments where leftover data is harmless (namespaced, periodically purged) so failed cleanups don't cascade.

### 7. Mock only what you don't own

Stub third-party services (payments, maps, analytics, email) at the network layer to remove external flakiness and cost. Keep your own backend real in E2E tests; use route fulfilment with error statuses only for tests specifically about failure states. Register routes before navigation.

### 8. Control ambient state

Pin timezone, locale, viewport, and feature flags in configuration; freeze the clock for time-dependent flows.

### 9. Prove isolation

Run the suite fully parallel, in shuffled order, and run new tests repeatedly (e.g. `--repeat-each`). Any test that only passes in sequence has hidden coupling.

## Rules

- No shared pages, drivers, or mutable records between tests.
- UI login is tested once; everything else reuses saved sessions.
- Preconditions come from APIs or fixtures, not UI clicks.
- Every created entity carries a worker- and run-unique name.
- Teardown lives in the fixture that created the data.
- Mock third parties, not your own backend.

## Examples

**Suite that only passed serially:** 120 tests shared `qa@example.com`; a profile-edit test broke the cart tests when run concurrently. Replaced with a setup project that creates one account per worker via the admin API and saves its storage state; cart and order data created per test with unique names. The suite now runs with 8 workers and has had no data-collision failures since.

**Slow checkout tests:** Each test added items by searching and clicking through the catalog (40 s). Replaced with a fixture that seeds the cart via API (1 s); one dedicated test still exercises search-and-add through the UI.

## Common Mistakes

- **Shared test accounts** across parallel workers.
- **Test B relying on data created by test A.**
- **`beforeAll` UI login** reused across a file — one failure cascades.
- **Mocking your own API** in E2E and missing integration bugs.
- **Cleanup in a final test** that doesn't run when earlier ones fail.

## When NOT to Use

- Diagnosing an already-flaky test — use `fix-flaky-test`.
- Generating realistic datasets — use `design-synthetic-test-data`.
- Structuring page interactions — use `apply-page-object-pattern`.
