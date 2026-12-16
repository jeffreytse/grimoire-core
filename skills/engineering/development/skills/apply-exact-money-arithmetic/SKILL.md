---
name: apply-exact-money-arithmetic
description: Use when code stores, computes, splits, converts, rounds, or displays monetary amounts — prices, fees, taxes, interest, refunds, FX — especially when you see float or double amounts, ad hoc rounding, a split that loses or gains a cent, or totals that disagree with line items.
source: IEEE 754-2019 (binary floating point cannot represent most decimal fractions); ISO 4217 currency codes and minor units; Martin Fowler, "Patterns of Enterprise Application Architecture" (2002) — Money pattern and allocation; Python decimal module docs (General Decimal Arithmetic spec); Java BigDecimal and RoundingMode docs; felipealvarenga/fintech-skills money-arithmetic and money-tests (MIT)
tags: [money, decimal, rounding, currency, fintech, iso-4217, allocation]
related: [design-double-entry-ledger, apply-property-based-testing, design-data-model, calculate-loan-amortization-schedule]
---

# Apply Exact Money Arithmetic

Represent money as an exact amount plus a currency, round only at defined points with a named rounding mode, and allocate remainders explicitly so that no cent is created or lost.

## Why This Is Best Practice

**Adopted by:** Fowler's Money pattern (amount + currency, with an `allocate` operation) is the standard object model; ISO 4217 defines each currency's minor-unit exponent; payment APIs (Stripe, Adyen) take integer minor units; Java's `BigDecimal` and Python's `decimal` exist for this purpose.
**Impact:** Binary floats cannot represent 0.10 exactly, so sums drift (`0.1 + 0.2 != 0.3`). Unspecified rounding produces totals that differ from the sum of lines, splits that leak cents, and ledgers that fail to balance — errors that are tiny per transaction but surface in reconciliation and audits.
**Why best:** Exact types plus an explicit rounding policy make results deterministic and reproducible across services and languages; the alternative is debugging cent discrepancies after they reach customers.

Sources: IEEE 754-2019; ISO 4217; Fowler, *PoEAA* (2002); Python `decimal` docs; felipealvarenga/fintech-skills

## Steps

### 1. Pick one representation and use it everywhere

- Integer minor units (`int64` cents) for storage and APIs, **or** a fixed-point decimal type (`NUMERIC(19,4)`, `BigDecimal`, `decimal.Decimal`) for computation.
- Always paired with an ISO 4217 code. Look up the exponent per currency — JPY has 0 decimals, USD 2, KWD/BHD 3 — never assume 2.
- Parse from strings, never from float literals (`Decimal("19.99")`, not `Decimal(19.99)`).

### 2. Wrap it in a Money type

A value object with `amount` and `currency` whose operations refuse to mix currencies. Adding USD to EUR is a type error, not a silent sum.

### 3. Write down the rounding policy

For each computation, record *where* rounding happens and *which mode*:
- Half-even (banker's) reduces bias across many operations; half-up is what many invoices and tax authorities expect. Follow the jurisdiction or contract rule when one exists.
- Round **once**, at the boundary the business defines (per line vs per invoice total for tax is a real legal choice). Keep full precision in intermediate steps.

### 4. Allocate, don't divide

Splitting 100.00 three ways is 33.34 + 33.33 + 33.33, not 3 × 33.33. Compute shares in minor units, then distribute the remainder one unit at a time by a deterministic rule (largest fractional part, or first N recipients). The parts must sum exactly to the whole. The same applies to pro-rata fees and refunds.

### 5. Convert currencies explicitly

Store the rate, its source, timestamp, and direction with the converted amount. Round in the target currency's exponent. Never convert back and forth and expect the original.

### 6. Format only at the edge

Display formatting (symbol, separators, locale) happens in the UI layer from the exact value. Never parse a formatted string back into an amount.

### 7. Pin it with tests

Property tests: allocation parts always sum to the total; `a + b - b == a`; no operation mixes currencies. Example tests: the 0.1 + 0.2 case, a 0-decimal currency, a 3-decimal currency, a split with remainder, the maximum amount.

## Rules

- No `float`/`double` for money, anywhere — including JSON (send strings or integer minor units).
- Every amount carries its currency.
- Rounding mode and rounding point are named in code, not left to language defaults.
- Splits use allocation with an explicit remainder rule.
- Database columns are integer or `NUMERIC` with enough scale for intermediate precision.

## Examples

**Leaking cent:** A refund split across three payment methods computed `round(total / 3, 2)` for each and refunded 99.99 of 100.00. Fixed with allocation: shares `[3334, 3333, 3333]` cents.

**Tax rounding:** Per-line rounding of 8.25% tax on 3 × 1.99 gives 0.48 total; rounding the invoice total gives 0.49. Both are legitimate; the code now names `TaxRounding.PER_INVOICE` because that is what the jurisdiction requires.

## Common Mistakes

- **`parseFloat` on amounts** in JavaScript and sending numbers in JSON.
- **Assuming two decimals** for every currency.
- **Rounding at every step**, compounding error.
- **Dividing instead of allocating**, so parts do not sum to the whole.
- **Converting currencies without storing the rate**, making the amount unauditable.

## When NOT to Use

- Scientific or statistical computations where amounts are estimates and floats are appropriate (e.g. a Monte Carlo revenue forecast).
- Pure display of a value already computed by an authoritative system.
