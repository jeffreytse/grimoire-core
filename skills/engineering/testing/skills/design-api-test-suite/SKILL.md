---
name: design-api-test-suite
description: Use when writing automated tests for HTTP or REST APIs from an OpenAPI spec, Postman collection, route handlers, or endpoint descriptions — the existing tests only cover happy paths, never check authorization or validation errors, or assert on status codes without checking response bodies and side effects.
source: OWASP API Security Top 10 (2023); OWASP Web Security Testing Guide v4.2; Glenford Myers et al., "The Art of Software Testing" (3rd ed., 2011) — equivalence partitioning and boundary value analysis; ISTQB Foundation Level Syllabus v4.0 (2023) — test techniques; RFC 9110, "HTTP Semantics" (2022); LambdaTest/agent-skills api-to-testcase-generator, postman-testcase-generator, newman (MIT)
tags: [api-testing, rest-api, boundary-value-analysis, authorization-testing, negative-testing, openapi]
related: [design-contract-testing, write-integration-test, review-owasp-api-checklist, write-openapi-spec, design-test-strategy, apply-authorization-control]
---

# Design API Test Suite

Derive API tests systematically from the contract: for each endpoint cover the happy path, input validation via equivalence classes and boundaries, authentication and object-level authorization, error handling, and side effects — asserting on status, body schema, and resulting state.

## Why This Is Best Practice

**Adopted by:** Equivalence partitioning and boundary value analysis are core test-design techniques in the ISTQB syllabus and Myers's *The Art of Software Testing*; the OWASP API Security Top 10 ranks broken object-level authorization as the top API risk, and the OWASP Web Security Testing Guide prescribes testing it explicitly.
**Impact:** API defects that reach production are disproportionately in negative paths — missing validation, wrong error codes, and one user reading another's objects — precisely the cases happy-path suites skip.
**Why best:** Ad hoc tests reflect what the author thought of; deriving cases from the spec with named techniques gives repeatable coverage and makes gaps visible.

Sources: OWASP API Security Top 10 (2023); OWASP WSTG; Myers et al. (2011); ISTQB CTFL v4.0; RFC 9110

## Steps

### 1. Extract the contract per endpoint

Method and path, auth scheme, path/query/header/body parameters with types, required fields, constraints (min/max, length, enum, format, nullable), response codes and schemas, and side effects (records created, events emitted, emails sent).

### 2. Happy paths

Minimal valid request (required fields only), full valid request (all optional fields), and representative variants. Assert status, response schema, key field values, and relevant headers (`Content-Type`, `Location` on create).

### 3. Input validation with partitions and boundaries

For each constrained field: one value per valid and invalid equivalence class, plus boundaries (min, min−1, max, max+1, empty, null, wrong type, unknown enum, malformed JSON, oversized payload). Expect 400/422 with a useful, consistent error body — and no side effect.

### 4. Authentication

No credentials → 401; malformed, expired, or revoked token → 401; valid token → success.

### 5. Authorization, including object level

Wrong role → 403. Critically, user A requesting or modifying user B's object by ID must fail (403 or 404 by policy) — test this for every endpoint that takes an object ID, including nested and bulk endpoints. Also test that clients can't set fields they shouldn't (role, owner, price) via mass assignment.

### 6. Semantics and edge behavior

Idempotency of PUT/DELETE and of POST with idempotency keys; not-found vs gone; conflict (409) on duplicates or version mismatch; pagination (first, last, past the end, invalid cursor); filtering and sorting combinations; concurrency where relevant.

### 7. Side effects and state

After writes, read back through the API or a test-only query to assert the resulting state; assert no state change after rejected requests.

### 8. Structure the suite

Group by endpoint; parameterize partition/boundary cases (`test.each`, `parametrize`); each test creates its own data and is independent; base URL and credentials from environment; descriptive names (`create_order_rejects_quantity_above_max`). Run in CI against an ephemeral or dedicated environment.

## Rules

- Every endpoint has happy, validation, authn, and authz tests.
- Object-level authorization is tested for every ID-taking endpoint.
- Boundaries are tested on both sides.
- Assert body and state, not just status code.
- Rejected requests must cause no side effects.
- Tests are independent and data-isolated.

## Examples

**`POST /orders` with `quantity` 1–100:** Cases: 1, 100 (valid boundaries), 0, 101, −1, "ten", null, missing (invalid) → each expects 422 with a field-specific error and no order created. Authz: user A creates an order; user B `GET /orders/{id}` → 404. Mass assignment: sending `"status": "paid"` on create is ignored or rejected.

**Suite that only checked 200s:** Added object-level authz tests across 14 ID-taking endpoints; two returned other tenants' data. Fixed before release.

## Common Mistakes

- **Status-only assertions** — a 200 with the wrong body passes.
- **Skipping object-level authz** — the most common serious API flaw.
- **Shared fixtures across tests** — order-dependent failures.
- **Testing only one invalid value per field.**
- **Hard-coded environments and secrets** in collections.

## When NOT to Use

- Verifying consumer/provider compatibility across teams — use `design-contract-testing`.
- Load and performance — use `design-load-test`.
- Full API security review — use `review-owasp-api-checklist`.
