---
name: design-card-data-scope-reduction
description: Use when a product accepts card payments or handles card numbers, bank accounts, or government IDs — especially when raw PANs touch your servers, logs, analytics, or support tools, or when a PCI DSS assessment looms and the cardholder data environment is "everything".
source: PCI Security Standards Council, PCI DSS v4.0 (Requirements 3, 4, 10, 12.5.2 scoping) and "Guidance for PCI DSS Scoping and Network Segmentation"; PCI SSC Self-Assessment Questionnaire (SAQ) A and A-EP eligibility; PCI SSC Tokenization Guidelines; NIST SP 800-122 "Guide to Protecting the Confidentiality of PII"; felipealvarenga/fintech-skills pii-and-card-data (MIT)
tags: [pci-dss, tokenization, cardholder-data, scope-reduction, pii, payments, security]
related: [apply-cryptographic-storage, design-tamper-evident-audit-trail, design-threat-model, design-data-retention, validate-external-input]
---

# Design Card Data Scope Reduction

Keep raw card numbers and other high-risk identifiers out of your systems entirely — collected by the processor's hosted fields, replaced by tokens, and redacted everywhere else — so the smallest possible set of components is in compliance scope.

## Why This Is Best Practice

**Adopted by:** PCI DSS defines scope as every system that stores, processes, or transmits cardholder data plus anything connected to it; the PCI SSC's scoping guidance and SAQ A (fully outsourced payment page) exist to reward architectures that never see the PAN. Major processors (Stripe Elements, Adyen, Braintree) ship hosted fields for this purpose.
**Impact:** A raw PAN in one log line or analytics event pulls that pipeline — and everything connected to it — into scope, multiplying audit cost and breach impact. Data you never hold cannot be stolen from you.
**Why best:** Encrypting card data you store is necessary but leaves you with key management, scope, and breach liability. Not holding it at all is strictly cheaper and safer for most businesses.

Sources: PCI DSS v4.0; PCI SSC Scoping and Segmentation Guidance; PCI SSC Tokenization Guidelines; NIST SP 800-122; felipealvarenga/fintech-skills

## Steps

### 1. Map where sensitive data could flow

Trace card data (PAN, CVV, track data), bank accounts, and government IDs through every path: browser/app, API gateway, backend, queues, databases, logs, APM traces, error trackers, analytics, support tools, data warehouse, backups, emails. Mark each component as touching or not touching the data.

### 2. Move collection to the processor

Use the processor's hosted payment page, iframe, or hosted fields and mobile SDKs so the PAN goes from the customer's device directly to the processor. Your backend receives only a token or payment-method id. This is typically what qualifies a merchant for the lighter SAQ A rather than SAQ D.

### 3. Store tokens, not data

Persist the processor token plus non-sensitive display data (brand, last 4, expiry month/year). Never store CVV/CVC after authorization — PCI DSS forbids it even encrypted. If you must hold PAN (e.g. you are a processor), isolate it in a dedicated vault service with its own network segment and keys.

### 4. Redact at every sink

Add redaction at the logging, tracing, and error-reporting layers (pattern match for PAN with Luhn check, IBAN, national ID formats) and deny-list sensitive fields in serializers. Test it: send a known test PAN through the system and search every sink for it.

### 5. Segment what remains in scope

Whatever must touch sensitive data lives in an isolated network segment with restricted access, separate credentials, and its own audit trail. Document the segmentation so an assessor can verify it.

### 6. Minimize other PII the same way

Apply the same pattern to government IDs and bank details: a vault or provider token, masked display, purpose-limited access, and defined retention.

### 7. Re-verify on every change

New integrations (a new analytics SDK, a support-chat widget that captures screen content) are the usual way PANs leak back into scope. Add a data-flow check to design review.

## Rules

- Raw PANs never reach your servers unless you are a payment processor or vault.
- Never store CVV after authorization.
- Display masked values only (first 6 / last 4 at most, per PCI DSS).
- Every log, trace, and analytics sink has automated redaction and is tested for leakage.
- Tokens are useless outside your processor account; treat them as sensitive but not as cardholder data.
- Segmentation is documented and tested, not assumed.

## Examples

**Scope collapse:** A checkout posted card fields to the merchant's backend, which forwarded them to the processor. Moving to hosted fields removed the backend, its database, logs, and queue from cardholder-data scope; the merchant moved from SAQ D to SAQ A.

**Leak found by canary:** Sending the test PAN `4242 4242 4242 4242` through checkout found it in the frontend session-replay tool, which recorded form inputs. Input masking was enabled and the recordings purged.

## Common Mistakes

- **Logging full request bodies** at the gateway, capturing PANs and IDs.
- **Storing CVV "temporarily"** for retries.
- **Session replay and analytics SDKs** recording payment form inputs.
- **Assuming encryption removes scope** — encrypted PAN with keys in your environment is still in scope.
- **Flat networks** that make every server part of the cardholder data environment.

## When NOT to Use

- You are building the vault or processor itself — you need the full PCI DSS control set and a QSA, not scope reduction alone.
- Non-payment PII governance in general — see `design-gdpr-compliance-program` and `design-data-retention`.
