---
name: design-offline-conversion-import
description: Use when ad platforms only see top-of-funnel events (form fills, sign-ups) while real value happens later in a CRM, call center, or store — smart bidding optimizes for junk leads, qualified and closed deals never reach Google Ads or Meta, or browser tracking loss is eroding reported conversions.
source: Google Ads Help — "About offline conversion imports", "About enhanced conversions for leads", "Best practices for offline conversion imports"; Google Data Manager API docs — events ingestion and user data formatting; Meta for Developers — Conversions API docs (deduplication, event match quality); google/skills data-manager-api-event-ingestion, data-manager-api-troubleshooting (Apache-2.0)
tags: [offline-conversions, conversion-tracking, enhanced-conversions, conversions-api, smart-bidding, crm-integration]
related: [design-ppc-campaign, diagnose-paid-search-performance-drop, calculate-roas-target, design-marketing-attribution-model, audit-marketing-funnel]
---

# Design Offline Conversion Import

Capture ad click identifiers and consented first-party identifiers at the first touch, carry them through the CRM, and send back qualified and closed outcomes with real values — normalized, hashed, deduplicated, and uploaded promptly — so bidding optimizes for revenue rather than form fills.

## Why This Is Best Practice

**Adopted by:** Google Ads (offline conversion import, enhanced conversions for leads, Data Manager API), Meta (Conversions API), Microsoft Advertising and LinkedIn all offer server-side conversion import for exactly this purpose, with documented best practices on identifiers, hashing, deduplication, and upload cadence.
**Impact:** Value-based bidding can only optimize toward the signal it receives; feeding it lead quality and revenue shifts spend toward the queries and audiences that produce customers. Server-side import is also more resilient to browser tracking restrictions than tags alone.
**Why best:** Optimizing on raw leads rewards cheap, low-quality volume; manual CSV uploads are late, inconsistent, and often duplicate online conversions.

Sources: Google Ads Help (offline conversion imports, enhanced conversions for leads); Google Data Manager API docs; Meta Conversions API docs

## Steps

### 1. Define the conversion ladder

Pick stages that are meaningful and frequent enough to learn from: lead → qualified lead → opportunity → closed-won, each as a separate conversion action with a value (actual or modeled expected value). Decide which stage bidding optimizes toward (primary) and which are observational.

### 2. Capture identifiers at the first touch

Store the click ID (`gclid`/`gbraid`/`wbraid`, `fbclid`/`_fbc`, `msclkid`) from the landing URL in a first-party cookie and hidden form field, and persist it on the CRM lead record with the click timestamp. Also capture consented first-party identifiers (email, phone) for enhanced-conversion matching.

### 3. Record consent

Store the user's ad-measurement consent status with the lead and pass it with each upload. Do not upload events for users who declined where consent is required (e.g. EEA under the EU user consent policy).

### 4. Normalize and hash user data

Before sending: trim whitespace, lowercase emails, format phone numbers to E.164, then SHA-256 hash per the platform's formatting rules. Never send unhashed PII unless the API explicitly encrypts it for you.

### 5. Send events with stable IDs for deduplication

Include a unique transaction/order/lead-stage ID per event. When the same conversion is also tracked online (pixel/tag), use the same event ID on both paths so the platform deduplicates. Use conversion adjustments (retract/restate) for refunds or cancelled deals rather than sending negative new conversions.

### 6. Upload promptly and on a schedule

Automate uploads from the CRM (daily or more often). Click-based imports must arrive within the platform's lookback window after the click; late uploads are dropped and stale signals slow bidding.

### 7. Monitor upload health

Track per action: events sent vs accepted, match rate, errors (invalid click ID, outside window, formatting). Alert on drops — a broken upload looks like a performance crash (`diagnose-paid-search-performance-drop`).

### 8. Switch bidding deliberately

Run the new actions as secondary until enough volume accumulates, then make the qualified/value action primary for value-based bidding; expect a learning period.

## Rules

- Click IDs and consent are captured at the first touch and stored on the CRM record.
- Every stage is its own conversion action with a value.
- PII is normalized then SHA-256 hashed per platform rules.
- Every event has a stable unique ID for deduplication.
- Uploads are automated and inside the lookback window.
- Upload match and error rates are monitored like production data.

## Examples

**B2B SaaS optimizing for demo requests:** Half the demos were students and competitors. Added qualified-opportunity and closed-won actions from the CRM with deal values, uploaded nightly with `gclid` and hashed email; switched to value-based bidding after volume built up. Spend shifted toward enterprise-intent queries and cost per qualified opportunity fell.

**Retailer double-counting:** Online purchases were tracked by tag and also imported from the order system without matching IDs, inflating conversions. Added the order ID as the event/transaction ID on both paths; the platform deduplicated and reported revenue matched the order system.

## Common Mistakes

- **Not persisting the click ID** — nothing to match later.
- **Hashing before normalizing** — `Jane@X.com ` and `jane@x.com` hash differently and fail to match.
- **Uploading weekly CSVs** — late, partial, and outside windows.
- **No deduplication** between tag and server events.
- **Optimizing on a stage too rare to learn from.**

## When NOT to Use

- Choosing an attribution model across channels — use `design-marketing-attribution-model`.
- Diagnosing why performance dropped — use `diagnose-paid-search-performance-drop`.
