---
name: design-double-entry-ledger
description: Use when designing or changing a wallet, balance, credits, payout, or settlement feature — any table that answers "how much does X hold or owe" — especially when the current design has a mutable balance column updated in place, or a "balance is wrong" bug nobody can trace to a transaction.
source: Luca Pacioli, "Summa de arithmetica" (1494) — double-entry bookkeeping; Martin Fowler, "Analysis Patterns" (1996) — Account, Entry, and Transaction patterns; Martin Kleppmann, "Designing Data-Intensive Applications" (2017) — immutable event logs and derived state; Modern Treasury and Square engineering writing on ledger design; felipealvarenga/fintech-skills double-entry-ledger (MIT)
tags: [ledger, double-entry, fintech, accounting, immutability, data-modeling, balances]
related: [design-data-model, apply-idempotent-operations, design-financial-reporting-system, design-postgres-schema, design-payment-reconciliation, apply-exact-money-arithmetic]
---

# Design Double Entry Ledger

Record every movement of value as an immutable, balanced journal entry and derive balances from those entries, so that any balance can be explained line by line and a whole class of bugs is rejected by the database.

## Why This Is Best Practice

**Adopted by:** Double-entry bookkeeping has been the basis of accounting since Pacioli codified it in 1494. Fowler's *Analysis Patterns* models it as Account/Entry/Transaction for software. Payment processors and fintechs (Stripe's balance transactions, Square's Books, Modern Treasury's Ledgers) expose ledger-shaped APIs rather than mutable balances.
**Impact:** A balance column updated in place is a cache with no source of truth — when it drifts, nobody can say which operation did it. A ledger makes every cent traceable, makes "debits = credits" a checkable invariant, and lets audits and reconciliations answer "why" from data instead of logs.
**Why best:** Alternatives (a mutable balance plus a free-form transaction log) let the two disagree silently. In a ledger the history *is* the state; balances are a pure function of postings and can be rebuilt at any time.

Sources: Pacioli (1494); Fowler, *Analysis Patterns* (1996); Kleppmann, *DDIA* (2017), ch. 11; felipealvarenga/fintech-skills

## Steps

### 1. Name the accounts before the tables

List every party and purpose that holds value: each customer wallet, the platform's revenue, fees payable, a clearing/suspense account per payment rail, the bank (cash) account, refunds payable. Give each a type — asset, liability, equity, revenue, expense — which sets its normal balance (assets and expenses increase with debits; liabilities, equity, revenue with credits). Customer funds you hold are a **liability** to you, not an asset.

### 2. Model entries and postings

- `journal_entry` — one business event (a charge, a payout, a fee): id, effective date, description, external reference, created at.
- `posting` — one line of an entry: entry id, account id, amount in minor units (integer), currency, direction (or signed amount).
- Enforce per entry and **per currency**: sum of debits = sum of credits. Put the check in the database (constraint, trigger, or a single write function that is the only path in), not only in application code.

### 3. Make entries immutable

No `UPDATE` or `DELETE` on entries or postings. Revoke those privileges from the application role. A mistake is corrected by a **reversing entry** that mirrors the original, followed by a correct entry — both linked to the original by id and reason.

### 4. Derive balances from postings

A balance is `SUM(postings)` for an account up to a point in time. For performance, keep a balance snapshot or materialized running balance that is written **in the same transaction** as the postings and can be rebuilt from them. Never let a snapshot be the only record.

### 5. Make posting idempotent

Every entry carries a unique external reference (payment intent id, webhook event id, payout id) with a unique constraint. A retried or duplicated event hits the constraint and returns the existing entry instead of double-posting.

### 6. Use clearing accounts for in-flight money

Money that has left one state but not arrived in another (authorized not captured, payout sent not settled) sits in a clearing account. A non-zero clearing balance that ages past the rail's settlement window is a reconciliation alert.

### 7. Close periods

After a period is reconciled and reported, lock it: new corrections post in the current period with a reference to the original date. Reports for closed periods then never change.

## Rules

- Amounts are integers in minor units (or fixed-point decimals) with an explicit currency; never floats.
- Every entry balances per currency; cross-currency movement goes through an FX account with two balanced legs.
- Entries and postings are append-only; corrections are reversals.
- Balances are derived; any cached balance is rebuildable and updated atomically with postings.
- Every entry has a unique external reference for idempotency.
- Overdraft prevention is a check against the derived balance inside the posting transaction (with row locking or serializable isolation), not a read-then-write in application code.

## Examples

**Card payment with a platform fee (customer pays 100.00, fee 2.90):**

```text
Entry "charge ch_123" (ref: ch_123)
  DR  processor_clearing        10000
  CR  merchant_wallet:m_42       9710   (liability)
  CR  platform_fee_revenue        290
Entry "settlement po_9" (ref: po_9)
  DR  bank_cash                 10000
  CR  processor_clearing        10000
```

**Wrong fee corrected:** reverse "charge ch_123" with the mirror postings (ref `ch_123:reversal`), then post the correct entry (ref `ch_123:v2`). The history shows both the error and the fix.

## Common Mistakes

- **Mutable `balance` column** updated with `balance = balance - x` as the only record.
- **Floats** for amounts — rounding drift breaks the balancing invariant.
- **Balancing across currencies** — 100 USD debit "balanced" by 92 EUR credit.
- **Deleting a wrong entry** instead of reversing it, destroying the audit trail.
- **Customer balances booked as company assets**, inverting the signs in every report.
- **No unique external reference**, so a replayed webhook pays out twice.

## When NOT to Use

- Statutory accounting policy, revenue recognition, or tax treatment — that is an accountant's call; see `design-financial-reporting-system`.
- Counters with no monetary or quota meaning (page views, likes).
- You are only integrating a provider that already owns the ledger and you store no balances yourself.
