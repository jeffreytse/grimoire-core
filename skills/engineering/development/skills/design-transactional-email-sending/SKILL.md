---
name: design-transactional-email-sending
description: Use when building the code path that sends application email (password resets, verification, receipts, notifications) — retries send duplicates, hard bounces and spam complaints are never recorded, mail goes out from an unauthenticated domain, transactional and marketing mail share one domain, or there is no delivery-event webhook.
source: RFC 7208 (SPF), RFC 6376 (DKIM), RFC 7489 (DMARC), RFC 8058 (one-click List-Unsubscribe); Google, "Email sender guidelines" (2024) and Yahoo sender requirements (2024); M3AAWG, "Sender Best Common Practices"; resend/resend-skills email-best-practices (MIT)
tags: [email, transactional-email, deliverability, idempotency, webhooks, suppression-list]
related: [audit-email-deliverability, design-email-marketing-campaign, apply-idempotent-operations, design-payment-webhook-fulfillment, review-secrets-management]
---

# Design Transactional Email Sending

Build application email as a pipeline — authenticated sending domain, suppression check, idempotent send with bounded retries, and delivery-event webhooks that feed the suppression list — so every message is sent once, to an address that can receive it.

## Why This Is Best Practice

**Adopted by:** Since February 2024 Gmail and Yahoo require SPF and DKIM for all senders and DMARC plus one-click unsubscribe for bulk senders; M3AAWG's sender best practices and email providers' official guidance (including Resend's) describe the same suppression, retry, and event-handling pipeline.
**Impact:** Unauthenticated mail is rejected or spam-foldered, so password resets silently never arrive. Retrying a timed-out send without an idempotency key emails users twice. Continuing to send to hard-bounced or complaining addresses damages the domain's reputation, which then hurts delivery of every other message, including critical ones.
**Why best:** Email delivery is asynchronous and lossy; the API "accepted" response is not delivery. Treating sending like any other at-least-once integration — idempotent requests, explicit retry policy, event webhooks — makes outcomes observable and keeps reputation healthy.

Sources: RFC 7208, RFC 6376, RFC 7489, RFC 8058; Google Email sender guidelines; Yahoo Sender Hub requirements; M3AAWG Sender BCP; resend/resend-skills email-best-practices

## Steps

### 1. Catalog the emails and classify them

List every message the app sends and mark each transactional (triggered by a user action, expected: reset, receipt, security alert) or marketing (promotional, newsletters). Marketing mail needs consent and unsubscribe; transactional mail must not be blocked by marketing opt-outs.

### 2. Separate and authenticate sending domains

Send transactional mail from its own subdomain (for example `mail.example.com`) and marketing from another, so a marketing reputation problem cannot block password resets. Publish SPF and DKIM for each, and a DMARC record that starts at `p=none` with reporting, then moves to `quarantine` and `reject` once reports are clean. Verify with DNS lookups before the first send.

### 3. Check suppression before every send

Keep a suppression table (normalized address, reason, timestamp, source message). Hard bounces and complaints are suppressed permanently; repeated soft bounces after a threshold; unsubscribes suppress marketing only.

### 4. Send idempotently

Derive the idempotency key from the business event (`password-reset-{userId}-{resetRequestId}`, `receipt-{orderId}`), not a fresh random value per attempt, and pass it with the send request. Send from a background job, not inline in the user's request.

### 5. Retry only what is retryable

Retry network errors, 429, and 5xx with exponential backoff and jitter, within the provider's idempotency-key window. Do not retry 4xx validation or authorization errors — fix the request and alert.

### 6. Consume delivery events

Expose a signature-verified webhook for delivered, bounced, complained, and delayed events. Update the suppression list automatically and record delivery status on the message so support can answer "did the email arrive?".

### 7. Make messages readable and compliant

Plain-text alternative, `lang` attribute, alt text, sufficient contrast, a recognizable From name, and for marketing a working `List-Unsubscribe` (one-click per RFC 8058) plus a physical address where law requires.

### 8. Monitor reputation

Track bounce and complaint rates per domain and watch Google Postmaster Tools. Warm up new domains gradually with engaged recipients.

## Rules

- ALWAYS authenticate every sending domain with SPF, DKIM, and DMARC.
- ALWAYS check suppression before sending and update it from webhook events.
- ALWAYS use a deterministic, event-based idempotency key.
- NEVER retry 4xx errors; NEVER retry without backoff.
- NEVER let marketing opt-outs or marketing reputation block transactional mail.

## Examples

**Duplicate receipts:** Sends timed out at the API gateway and the job retried, so customers got two or three receipts. Adding `Idempotency-Key: receipt-{orderId}` made retries return the original send.

**Reset emails vanishing:** Resets came from the root domain shared with newsletters; a campaign spike in complaints pushed resets to spam. Transactional mail moved to `notify.example.com` with its own DKIM, and complaint-rate alerts were added for marketing.

## Common Mistakes

- **Treating "202 Accepted" as delivered** with no event webhook.
- **`Date.now()` or a new UUID per attempt** as the idempotency key.
- **Jumping straight to `p=reject`** before confirming every legitimate sender is aligned.
- **Re-sending to hard-bounced addresses** because the bounce was only logged.
- **Sending inline in the HTTP request**, so provider latency slows signup.

## When NOT to Use

- Diagnosing an existing spam-folder or reputation problem — use `audit-email-deliverability`.
- Planning campaign content, segmentation, and cadence — use `design-email-marketing-campaign`.
- Cold sales outreach — different consent and volume rules apply.
