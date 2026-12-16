---
name: design-payment-webhook-fulfillment
description: Use when integrating a payment provider (Stripe, Adyen, PayPal, Paddle) and deciding where orders get fulfilled — fulfillment runs on the success/redirect page, webhooks are treated as optional, signatures are not verified, duplicate or out-of-order events double-ship, or delayed payment methods (bank debits, vouchers) are marked paid too early.
source: Stripe documentation, "Fulfill orders" (docs.stripe.com/checkout/fulfillment), "Receive Stripe events in your webhook endpoint" — signature verification, duplicate events, event ordering (docs.stripe.com/webhooks), and "Idempotent requests"; Adyen documentation, "Webhooks" best practices; stripe/ai stripe-best-practices (MIT)
tags: [payments, webhooks, fulfillment, idempotency, event-driven, ecommerce]
related: [apply-idempotent-operations, review-secrets-management, audit-state-changing-entry-points, review-owasp-api-checklist, design-error-handling]
---

# Design Payment Webhook Fulfillment

Drive order fulfillment from verified, idempotently processed payment-provider events — not from the customer's browser returning to a success page — and handle asynchronous payment outcomes explicitly.

## Why This Is Best Practice

**Adopted by:** Stripe's fulfillment guide states that fulfillment belongs in an event handler because customers are not guaranteed to reach the landing page, and its webhook guide requires signature verification and duplicate-event handling; Adyen and PayPal publish the same webhook-first guidance.
**Impact:** Redirect-based fulfillment misses orders when the customer closes the tab or loses connectivity after paying, and can be spoofed by visiting the success URL. Unverified webhook endpoints accept forged "paid" events. Providers deliver events at least once and not necessarily in order, so non-idempotent handlers ship twice or regress state.
**Why best:** The provider's signed event stream is the only source of truth that arrives regardless of client behavior. Treating it as at-least-once, unordered input and making fulfillment idempotent gives exactly-once business effects on an unreliable channel.

Sources: docs.stripe.com/checkout/fulfillment; docs.stripe.com/webhooks; docs.stripe.com/api/idempotent_requests; Adyen webhook docs; stripe/ai stripe-best-practices

## Steps

### 1. Make the webhook a required part of the design

List the events that change business state: payment succeeded, asynchronous payment succeeded/failed, refunds, disputes, subscription renewals and cancellations. The integration is not complete until these have handlers — especially for subscriptions and delayed payment methods.

### 2. Verify every event

Verify the provider's signature on the raw request body with the endpoint's signing secret before parsing or acting. Reject stale timestamps. Keep the signing secret in a secrets manager, separate per environment. Optionally also restrict the endpoint to the provider's published IP ranges.

### 3. Acknowledge fast, process durably

Return 2xx quickly after verification and persisting the event (or enqueueing it); do slow work (emails, inventory, provisioning) in a background job. Slow handlers cause provider timeouts and redelivery.

### 4. Make processing idempotent

Record processed event IDs with a unique constraint and skip repeats. Make the fulfillment itself idempotent too: `fulfill(order_id)` checks whether the order is already fulfilled inside the same transaction that marks it, because the redirect page and two event types may all trigger it.

### 5. Tolerate out-of-order delivery

Do not assume event order. Either compare against the object's current state (fetch the latest payment/session from the provider API before acting) or apply state transitions only forward.

### 6. Handle asynchronous payment methods

Fulfill only when the payment status is paid. For delayed methods, the "checkout completed" event can arrive while payment is still pending; wait for the "async payment succeeded" event and handle "async payment failed" by cancelling or notifying.

### 7. Use the redirect only for UX

The success page shows status by reading the order from your database (or polling it); it may call the same idempotent `fulfill` for a faster experience, but correctness never depends on it.

### 8. Reconcile and monitor

Alert on webhook delivery failures and signature rejections. Run a periodic reconciliation that lists recent paid sessions from the provider API and fulfills any your system missed.

## Rules

- NEVER fulfill solely from the client redirect or a client-supplied "paid" flag.
- NEVER process an event before verifying its signature.
- ALWAYS deduplicate by event ID and make `fulfill` idempotent.
- NEVER assume events arrive once or in order.
- ALWAYS distinguish "checkout completed" from "payment succeeded" for delayed payment methods.

## Examples

**Lost orders:** A shop fulfilled on `/success?session_id=...`; roughly a few orders a week were paid but never shipped because customers closed the tab during 3-D Secure redirects. Moving fulfillment to the `checkout.session.completed` handler (plus nightly reconciliation) closed the gap.

**Double shipment:** A timeout in the handler caused redelivery and two shipments. Fix: insert `event.id` into `processed_events` (unique) and guard `UPDATE orders SET status='fulfilled' WHERE id=$1 AND status='paid'`, shipping only when one row changed.

**SEPA debit:** Orders were shipped on session completion while the debit was still pending and later failed. Handler now ships on `checkout.session.async_payment_succeeded` and cancels on `async_payment_failed`.

## Common Mistakes

- **"We'll add webhooks later"** for a proof of concept that then goes live.
- **Parsing JSON before verifying the signature**, which changes the raw body and breaks verification.
- **Doing all fulfillment work inline** in the webhook request.
- **One shared signing secret** across test and live environments.
- **No reconciliation job**, so a provider outage silently drops fulfillments.

## When NOT to Use

- Choosing a payment provider or pricing model — this skill covers fulfillment mechanics only.
- In-person card-present terminals with synchronous results — follow the terminal SDK's flow.
- General idempotency design for non-payment operations — use `apply-idempotent-operations`.
