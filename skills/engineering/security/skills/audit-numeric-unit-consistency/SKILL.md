---
name: audit-numeric-unit-consistency
description: Use when reviewing code that mixes units, currencies, token decimals, fixed-point scales, prices, rates, or time units — DeFi protocols, billing, financial calculations, oracles, scientific or embedded code — and a formula "looks standard" but nobody has checked that every operand has compatible dimensions and scale.
source: Mars Climate Orbiter Mishap Investigation Board, Phase I Report (NASA, 1999); Kennedy, "Dimension Types" (ESOP 1994) and F# units of measure; trailofbits/skills dimensional-analysis (CC-BY-SA-4.0)
tags: [dimensional-analysis, units, decimals, fixed-point, defi-security, arithmetic-bugs]
related: [apply-dimensional-analysis, review-token-integration, design-oracle-security, apply-illegal-states-unrepresentable, validate-security-finding]
---

# Audit Numeric Unit Consistency

Annotate every numeric value with its unit and scale (e.g., `D18{tok}`, `D8{USD/tok}`, `{s}`), propagate those annotations through each formula, and flag any operation that adds, compares, or assigns values whose dimensions or decimal scales differ.

## Why This Is Best Practice

**Adopted by:** Dimensional analysis is standard engineering practice; languages and libraries enforce it in types (F# units of measure, Rust `uom`, Boost.Units, Python `pint`). DeFi auditors routinely review decimal scaling because tokens and oracles use different precisions.
**Impact:** NASA lost the Mars Climate Orbiter (1999) because one software component produced impulse in pound-force seconds while another expected newton-seconds. In DeFi, decimal mismatches between tokens (6 vs 18 decimals) and oracle feeds (often 8 decimals) have caused mispriced collateral and drained pools.
**Why best:** Unit bugs are invisible to type systems that treat every quantity as an integer, and formulas copied from another protocol carry assumptions about decimals. Explicit annotations make every mismatch checkable line by line.

Sources: NASA MCO Mishap Investigation Board (1999); Kennedy, ESOP 1994; F# units of measure docs; trailofbits/skills dimensional-analysis

## Steps

### 1. Build a unit vocabulary

List base units for the domain: tokens per asset, shares, unit of account (USD), seconds, basis points, dimensionless ratios `{1}`. Record each token's and oracle's decimals.

### 2. Annotate anchors

Annotate values whose units are known with certainty: storage variables, function parameters, oracle outputs, constants (`1e18` = `D18{1}`), external call returns. Format: `[precision]{unit}` such as `D18{tok}`, `D27{USD/tok}`.

### 3. Propagate through formulas

Multiplication multiplies units and adds decimal exponents; division divides units and subtracts exponents; addition, subtraction, comparison, and assignment require identical units and scale. Annotate intermediate results.

### 4. Flag mismatches

- Adding or comparing different tokens or different scales
- Price direction confusion (`{A/B}` used as `{B/A}`)
- Missing rescale after an oracle call or cross-token conversion
- Decimals used as an amount, or an amount used as decimals
- Rounding direction that favors the user in a protocol-solvency calculation
- Time units mixed (ms vs s, blocks vs seconds)

### 5. Verify each finding

Write a concrete numeric example with realistic values showing the wrong result, and a test that reproduces it.

### 6. Leave annotations in the code

Keep dimensional comments or, better, adopt unit types/wrappers so the compiler enforces consistency going forward.

## Rules

- Every arithmetic operand has an explicit unit and scale.
- Addition and comparison require identical dimensions and scales.
- "All tokens use 18 decimals" is verified per token, never assumed.
- Formulas copied from elsewhere are re-derived in this context.
- Report only dimensional findings; note other bugs separately.

## Examples

**Oracle scale:** `collateralValue = amount * price` where `amount` is `D6{USDC}` and `price` is `D8{USD/USDC}` gives `D14{USD}`, but the result is compared to `debt` in `D18{USD}` → collateral undervalued by 10^4. Fix: rescale before comparing.

**Ratio confusion:** `shares = assets * totalAssets / totalSupply` → units `{tok·tok/share}`, not `{share}`; the operands are inverted.

## Common Mistakes

- **"The formula looks correct."** Trace it.
- **"It's just a ratio."** Ratios of what?
- **"The oracle handles conversion."** Oracle outputs have their own scale.
- **Annotating only the obvious files** and skipping helper libraries.

## When NOT to Use

- Code with no numeric conversions (CRUD, UI).
- Deriving physical relationships — use `apply-dimensional-analysis` in science.
- General smart contract audits — this is one focused pass within them.
