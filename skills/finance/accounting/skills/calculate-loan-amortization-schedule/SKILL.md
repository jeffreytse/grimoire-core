---
name: calculate-loan-amortization-schedule
description: Use when building or checking a loan, installment, BNPL, or lease schedule — computing payments, interest per period, and remaining principal — especially when the schedule does not end at exactly zero, interest disagrees with a lender's statement by cents, or nobody can say which day-count convention or rate basis the code uses.
source: Standard annuity mathematics (e.g. Kellison, "The Theory of Interest", 3rd ed., 2009); ISDA 2006 Definitions — day count fractions (30/360, Actual/365 Fixed, Actual/360); US Regulation Z (Truth in Lending) Appendix J — APR calculation; EU Consumer Credit Directive 2008/48/EC Annex I — APRC formula; felipealvarenga/fintech-skills interest-and-amortization (MIT)
tags: [amortization, loans, interest, day-count, apr, fintech, schedules]
related: [apply-exact-money-arithmetic, design-double-entry-ledger, calculate-mortgage-affordability, calculate-total-cost-of-ownership]
---

# Calculate Loan Amortization Schedule

Produce an installment schedule from an explicit rate basis, compounding period, day-count convention, and rounding policy, so that every period's interest is reproducible and the final balance is exactly zero.

## Why This Is Best Practice

**Adopted by:** The level-payment annuity formula is standard in actuarial and financial mathematics texts; day-count conventions are codified by ISDA; consumer-credit law (US Regulation Z, EU Consumer Credit Directive) prescribes how APR/APRC must be computed and disclosed.
**Impact:** Unstated conventions are the main source of cent-level disagreements with lenders, failed regulatory APR checks, and schedules that leave a residual 0.01 or overpay on the last installment. Errors compound across thousands of loans into material reconciliation differences.
**Why best:** Writing the conventions down as parameters makes the schedule auditable and lets it match a counterparty exactly; ad hoc formulas copied from a spreadsheet silently embed one convention.

Sources: Kellison (2009); ISDA 2006 Definitions §4.16; 12 CFR 1026 Appendix J; Directive 2008/48/EC Annex I; felipealvarenga/fintech-skills

## Steps

### 1. Pin the inputs and conventions

Record: principal, currency, nominal annual rate and whether it is nominal or effective, compounding/payment frequency, number of periods, first payment date, day-count convention (30/360, Actual/365F, Actual/360, Actual/Actual), fees and whether they are financed, and the rounding mode (see `apply-exact-money-arithmetic`). Ambiguity here is the bug.

### 2. Compute the periodic rate

For a nominal annual rate `j` paid `m` times a year, `i = j / m`. For an effective annual rate `r`, `i = (1 + r)^(1/m) − 1`. For irregular periods, interest = balance × annual rate × day-count fraction for that period.

### 3. Compute the level payment

`PMT = P × i / (1 − (1 + i)^−n)`, with `i = 0` handled separately (`PMT = P / n`). Round the payment once, using the agreed mode.

### 4. Build the schedule period by period

For each period: interest = round(balance × periodic rate or day-count accrual); principal = payment − interest; new balance = balance − principal. Allocate payments in the documented order (typically fees, then interest, then principal).

### 5. Settle the last period exactly

Because the payment was rounded, the final period absorbs the residual: last payment = remaining balance + its interest. The schedule must end at exactly 0.00, and the sum of principal portions must equal the original principal.

### 6. Handle events by recomputing forward

Prepayments, missed payments, rate changes, and payment holidays recompute the remaining schedule from the actual balance on that date — state whether a prepayment shortens the term or lowers the payment.

### 7. Compute APR/APRC separately

The disclosed APR includes fees and is solved iteratively (internal rate of return over the actual cash-flow dates) using the regulator's formula. Do not report the nominal rate as APR.

## Rules

- Every schedule records its rate basis, day-count convention, and rounding mode.
- Use exact decimal arithmetic; round per period, never accumulate unrounded drift into the balance.
- Sum of principal portions equals the principal; final balance equals zero.
- APR is computed by the jurisdiction's formula, including fees, not copied from the nominal rate.
- Recompute from the actual balance after any off-schedule event.

## Examples

**Worked payment:** 10,000.00 at 6% nominal, monthly, 12 periods. `i = 0.005`; `PMT = 10000 × 0.005 / (1 − 1.005^−12) ≈ 860.66`. Period 1 interest = 50.00, principal = 810.66, balance = 9,189.34. The 12th payment is adjusted to clear the remaining balance exactly.

**Cent mismatch explained:** A partner bank's first-period interest was 49.32, not 50.00. Their contract used Actual/365F on a 30-day first period (10000 × 0.06 × 30/365 = 49.32); the code assumed 30/360. The day-count convention became a loan parameter.

## Common Mistakes

- **Mixing nominal and effective rates** (dividing an effective annual rate by 12).
- **Floating-point balances** that end at 0.0000003 or −0.01.
- **No final-period adjustment**, leaving a residual cent or overcharging.
- **Assuming 30/360** when the contract says Actual/365 (or the reverse).
- **Reporting the note rate as APR**, ignoring financed fees.

## When NOT to Use

- Personal decisions about whether to take a loan or refinance — use affordability and total-cost analyses like `calculate-mortgage-affordability`.
- Complex structured products (negative amortization ARMs, bonds with embedded options) that need specialist pricing models.

> This is educational content, not financial advice. Consult a licensed financial advisor for personal decisions.
