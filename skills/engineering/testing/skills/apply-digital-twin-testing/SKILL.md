---
name: apply-digital-twin-testing
description: Use when end-to-end tests need external services — payments, webhooks, OAuth, email, billing, third-party APIs — and running against live keys is unsafe or flaky while hand-written mocks drift from reality, so you need contract-backed local fakes that let full flows run headlessly.
source: Martin Fowler, "TestDouble" and "ContractTest" (martinfowler.com); Pact contract testing documentation; Stripe testing documentation (stripe-mock, test mode); IETF RFC 9457 Problem Details for HTTP APIs; garrytan/gstack digital-twin (MIT)
tags: [contract-testing, service-virtualization, end-to-end-testing, test-doubles, webhooks, integration-testing]
related: [design-contract-testing, design-test-pyramid, apply-test-behavior-not-implementation, apply-hexagonal-architecture, fix-flaky-test]
---

# Apply Digital Twin Testing

Replace each external dependency in end-to-end tests with a local "twin" chosen from the cheapest faithful tier — official simulator, spec-driven proxy, recorded cassettes, or a minimal local server — validate it against the provider's contract, isolate it from real networks and credentials, and assert on observable outcomes rather than mock call choreography.

## Why This Is Best Practice

**Adopted by:** Contract testing (Pact) and service virtualization (WireMock, Prism, Microcks) are standard for testing integrations; providers such as Stripe ship official mocks and CLIs for local testing; LocalStack emulates AWS. gstack's `/digital-twin` codifies a buy-before-build router and safety rules.
**Impact:** Twins make full flows deterministic, fast, and safe — no live charges, no rate limits, no shared sandboxes. Validating twins against a pinned spec prevents the classic failure of mocks that pass while production breaks.
**Why best:** The alternatives — live third-party calls in CI or ad-hoc mocks asserting call order — are flaky and unsafe, or test implementation details. Contract-backed twins test real behavior at the boundary.

Sources: Fowler, "TestDouble", "ContractTest"; Pact docs; Stripe testing docs; RFC 9457; garrytan/gstack

## Steps

### 1. List external boundaries

Each service the flow touches: what it receives, what it returns, what events it sends (webhooks).

### 2. Pick the cheapest faithful tier

1. Official simulator (e.g., stripe-mock, LocalStack, Firebase emulators)
2. Spec-driven proxy from a pinned OpenAPI/contract (Prism, WireMock, Pact)
3. Recorded/synthetic cassettes for read-heavy APIs — synthetic data only
4. Minimal local HTTP twin for stateful, signed-webhook, or fault-injection gaps

### 3. Enforce the contract

Validate requests and responses against the pinned spec; return clear errors (e.g., RFC 9457 problem details) for schema violations or unknown routes.

### 4. Isolate

Inject twin URLs through config; fail closed unless the URL is loopback; bind ephemeral ports; use test credentials only and refuse live keys; block outbound network in the test runner where possible.

### 5. Assert observable outcomes

At-most-once charges, webhook signature verification, retry idempotency, no unauthorized sends — not which private helper was called.

### 6. Keep thin live smoke tests

Twins supplement, not replace, a few scheduled checks against the real sandbox to catch provider drift.

## Rules

- Buy (official simulator) before build.
- Twins validate against a pinned contract.
- Loopback-only, test credentials only.
- Assert outcomes, not call order.
- Keep a thin live smoke suite.

## Examples

**Subscription billing:** stripe-mock for API calls, a small local twin that signs and replays `invoice.paid` webhooks with retries. Tests assert the account upgrades exactly once despite duplicate webhooks. A weekly smoke test against Stripe test mode catches API changes.

## Common Mistakes

- **Mocks that drift** from the real API.
- **Live keys in CI.**
- **Asserting call order** instead of outcomes.
- **Twins reachable from outside localhost.**
- **No live smoke** to catch provider changes.

## When NOT to Use

- Pure unit tests of internal logic — use fast unit tests.
- Consumer/provider contract agreements between your own services — use `design-contract-testing`.
- Load testing third-party limits.
