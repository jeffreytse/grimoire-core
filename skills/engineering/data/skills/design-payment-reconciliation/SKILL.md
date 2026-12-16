---
name: design-payment-reconciliation
description: Use when building or fixing a process that matches internal payment, ledger, or order records against processor reports, bank statements, or payout files — especially when finance closes the month with spreadsheets, when unexplained differences are written off, or when nobody notices a missing settlement for weeks.
source: AICPA and standard accounting practice — bank reconciliation and three-way matching; Stripe docs, "Payout reconciliation report"; ISO 20022 camt.053 bank-to-customer statement; Modern Treasury engineering writing on reconciliation; felipealvarenga/fintech-skills reconciliation (MIT)
tags: [reconciliation, payments, fintech, ledger, settlement, data-quality, accounting]
related: [design-double-entry-ledger, design-webhook-receiver, design-financial-reporting-system, design-data-pipeline, apply-exact-money-arithmetic]
---

# Design Payment Reconciliation

Match every internal money record to its external counterpart automatically, classify every difference into a named break with an owner and an age, and never let a difference disappear without an explanation.

## Why This Is Best Practice

**Adopted by:** Bank reconciliation is a standard internal control in every accounting framework and audit; payment processors publish settlement and payout reconciliation reports precisely so merchants can match them; banks deliver ISO 20022 camt.053 / MT940 statements for automated matching.
**Impact:** Without reconciliation, failed payouts, double charges, processor fee changes, and webhook gaps are discovered by customers or auditors months later. Automated matching turns those into daily, aged, owned exceptions.
**Why best:** Manual spreadsheet matching does not scale and hides plugs; reconciling only totals hides offsetting errors. Line-level matching with explicit break categories is the only approach that both scales and explains every cent.

Sources: AICPA audit guidance on cash reconciliation; Stripe payout reconciliation docs; ISO 20022 camt.053; felipealvarenga/fintech-skills

## Steps

### 1. Define the sides and the grain

Name each pair to reconcile: internal ledger ↔ processor balance transactions; processor payouts ↔ bank statement lines; orders ↔ captured payments. For each pair, decide the grain (per transaction, per payout batch) and the fields that must agree (amount, currency, date window, status).

### 2. Ingest external data immutably

Load processor reports and bank statements as raw, append-only files with their source, retrieval time, and checksum, then parse into normalized rows. Re-running a day must give the same result.

### 3. Match deterministically first

Match on strong keys (processor id, payout id, end-to-end reference) before fuzzy rules. Then apply narrower heuristics (amount + date window + counterparty) with a confidence level. Support one-to-many (one payout = many charges minus fees and refunds) and many-to-one matches.

### 4. Classify every unmatched item as a break

Named categories, each with a default owner and SLA:
- **Timing** — in flight, expected to clear within the rail's window.
- **Missing internal** — external record with no internal counterpart (missed webhook, manual action at the processor).
- **Missing external** — internal record the provider never confirmed.
- **Amount mismatch** — fees, FX, partial capture, rounding.
- **Duplicate** — two internal records for one external.

### 5. Age and escalate

Timing breaks that exceed their window are reclassified as real breaks. Dashboards show count and value by category and age bucket. Alert on value thresholds and on any break older than its SLA.

### 6. Resolve through the ledger

Fixes are new ledger entries (adjustment, fee, write-off) with a reason code and approver, never edits to matched data. A write-off above a threshold needs a second approver.

### 7. Prove completeness

Daily control totals: sum of matched + unmatched = total on each side. A reconciliation run that silently processed half a file is worse than none.

## Rules

- Reconcile at line level, then check totals — never totals alone.
- Raw external files are immutable and re-processable.
- Every break has a category, owner, age, and value; nothing is unexplained.
- Resolution happens via reversing or adjusting entries with an audit trail.
- Run daily (or per settlement cycle), not monthly.

## Examples

**Missing payouts found:** Matching processor payouts to bank camt.053 lines surfaced two payouts marked "paid" at the processor with no bank credit after 3 business days. Classified as missing external, escalated to the processor; the bank account details had changed.

**Fee change caught:** A run of amount mismatches of exactly 0.30 per charge showed the processor had changed its fixed fee. The internal fee model was updated and an adjustment entry posted for the affected period.

## Common Mistakes

- **Reconciling only end-of-day totals**, where a double charge and a missed charge cancel out.
- **A "miscellaneous" plug account** that absorbs differences without explanation.
- **Editing internal records to match** the external side instead of posting adjustments.
- **No date-window logic**, so every in-flight item becomes a false break.
- **Monthly runs**, so a broken integration loses a month of money before anyone looks.

## When NOT to Use

- Statutory reporting and audit sign-off — reconciliation feeds them but is not a substitute; see `design-financial-reporting-system`.
- Systems that never touch real money movement (internal points with no cash backing).
