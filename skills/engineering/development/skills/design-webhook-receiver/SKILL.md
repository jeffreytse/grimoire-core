---
name: design-webhook-receiver
description: Use when building or reviewing an endpoint that receives webhooks from a payment provider, SaaS, or partner system — especially when events arrive duplicated, out of order, or unsigned, when the handler does slow work before returning 200, or when a missed event left a payment or subscription in the wrong state.
source: Stripe docs, "Receive Stripe events in your webhook endpoint" (signature verification, duplicate events, event ordering); Standard Webhooks specification (standardwebhooks.com); GitHub docs, "Best practices for using webhooks"; OWASP SSRF and input validation guidance; felipealvarenga/fintech-skills webhook-handling and idempotent-payments (MIT)
tags: [webhooks, idempotency, signature-verification, event-driven, payments, at-least-once]
related: [apply-idempotent-operations, validate-external-input, design-event-driven-architecture, design-double-entry-ledger, design-payment-reconciliation]
---

# Design Webhook Receiver

Verify every webhook's signature on the raw body, persist it, acknowledge fast, and process it asynchronously and idempotently against the provider's current state, so duplicates, reordering, and outages never corrupt your data.

## Why This Is Best Practice

**Adopted by:** Stripe, GitHub, Shopify, and the Standard Webhooks spec all document the same contract: delivery is at-least-once, order is not guaranteed, payloads are signed with an HMAC and a timestamp, and receivers must respond quickly (2xx) or the sender retries.
**Impact:** Receivers that assume exactly-once, in-order delivery double-credit wallets on retries, regress a subscription from `active` to `past_due` when an old event arrives late, or accept forged events from anyone who finds the URL.
**Why best:** Treating the webhook as a durable, verified *notification* and reconciling against authoritative state is robust to every delivery failure mode; trusting the payload as a command is not.

Sources: Stripe webhook docs; standardwebhooks.com; GitHub webhook best practices; felipealvarenga/fintech-skills

## Steps

### 1. Verify the signature on the raw bytes

Compute the HMAC over the exact raw request body (before JSON parsing or re-serialization) plus the timestamp as the provider specifies. Compare with a constant-time function. Reject timestamps outside a tolerance window (e.g. 5 minutes) to block replays. Support multiple active secrets so you can rotate without downtime.

### 2. Persist, then acknowledge

Write the event (id, type, raw payload, received-at) to an inbox table and return 2xx. Do no slow work — no external calls, no emails — before responding. A unique constraint on the provider's event id makes duplicate deliveries a no-op insert.

### 3. Process asynchronously from the inbox

A worker picks unprocessed events, marks them processing, and records the outcome. Failures retry with backoff and land in a dead-letter state with an alert after a bounded number of attempts.

### 4. Make the effect idempotent

The side effect (ledger posting, order fulfillment) is keyed on the event id or the underlying object id with a unique constraint, inside the same transaction that marks the event processed. Running the handler twice yields the same state.

### 5. Do not trust order — or the payload

Events can arrive late. Either compare the object's version/timestamp and ignore stale updates, or — more robust — treat the event as a hint and **fetch the current object from the provider API** before acting. Only then move your state machine, and only along allowed transitions.

### 6. Backfill what you missed

Webhooks get dropped during your outages and after retries expire. Run a periodic job that lists recent objects/events from the provider's API and processes anything not in the inbox. This is the safety net reconciliation relies on.

### 7. Observe it

Metrics: receive rate, signature failures, processing lag, dead-letter count, oldest unprocessed event. Alert on lag and dead letters, not just on 5xx.

## Rules

- Verify signatures on the raw body with constant-time comparison and a timestamp tolerance.
- Return 2xx only after the event is durably stored; return non-2xx if storage fails so the sender retries.
- Unique constraint on the provider event id.
- Effects are idempotent and ordered by authoritative state, not arrival order.
- A scheduled backfill covers missed deliveries.
- Never log full payloads containing card data, tokens, or PII.

## Examples

**Double credit fixed:** A `payment.succeeded` handler credited the wallet, then timed out calling an email service; the provider retried and the wallet was credited again. Fix: insert into `webhook_inbox` (unique event id), return 200, and post the ledger entry with the payment id as its unique reference in the worker.

**Out-of-order subscription events:** `subscription.updated (active)` arrived before a delayed `subscription.updated (past_due)` from an hour earlier. The handler now re-fetches the subscription from the API and applies its current status.

## Common Mistakes

- **Parsing JSON before verifying**, so the re-serialized body never matches the signature (or verification is skipped "temporarily").
- **Doing the work inline** and timing out, triggering retries that duplicate effects.
- **Trusting payload amounts or statuses** without fetching the source object.
- **No backfill**, so a one-hour outage silently loses events forever.
- **`==` string comparison** of signatures, leaking timing information.

## When NOT to Use

- Internal event buses you control end to end with exactly-once semantics — use `design-event-driven-architecture`.
- Polling integrations with no push delivery.
