---
name: apply-spreadsheet-modeling-standards
description: Use when building or editing any spreadsheet that calculates — budget, forecast, pricing model, capacity plan, commission calculator, operating model — especially when an AI agent or script generates it, and the workbook has hardcoded results pasted where formulas belong, numbers typed inside formulas, unlabeled assumptions, inconsistent formulas across periods, #REF! or #DIV/0! errors, or no way to tell inputs from calculations.
source: FAST Standard Organisation, "The FAST Standard" (Flexible, Appropriate, Structured, Transparent); ICAEW, "Financial Modelling Code" (2018); Raymond Panko, "What We Know About Spreadsheet Errors" (Journal of End User Computing, 1998; revised online); European Spreadsheet Risks Interest Group (EuSpRIG) research and best-practice papers; anthropics/skills xlsx (Apache-2.0)
tags: [spreadsheet-modeling, excel, financial-modeling, model-integrity, formula-hygiene, input-color-coding, spreadsheet-errors]
related: [write-financial-model, calculate-dcf, design-cash-flow-forecast, calculate-startup-unit-economics, run-scenario-planning, design-kpi-dashboard]
---

# Apply Spreadsheet Modeling Standards

Build every calculating spreadsheet so it recalculates from clearly marked, sourced inputs — formulas instead of pasted results, no constants buried in formulas, consistent formulas across rows, standard number formats, and zero formula errors — and spot-check that formulas are right, not merely error-free.

## Why This Is Best Practice

**Adopted by:** The FAST Standard and the ICAEW Financial Modelling Code codify these conventions for finance, consulting, and project-finance modeling; investment banks and transaction-services teams use the blue-inputs/black-formulas color convention. Anthropic's xlsx skill enforces the same rules for AI-generated workbooks.
**Impact:** Field audits and experiments summarized by Panko and EuSpRIG consistently find errors in a large share of operational spreadsheets, and EuSpRIG maintains a catalogue of public losses caused by them. Most are silent: a hardcode or an off-by-one range produces plausible numbers with no error flag.
**Why best:** Pasting computed values (common when a script calculates totals in code) makes the sheet stale the moment an input changes; constants inside formulas hide assumptions from reviewers. Transparent, consistent structure is what makes errors findable.

Sources: FAST Standard; ICAEW Financial Modelling Code (2018); Panko (1998); EuSpRIG; anthropics/skills xlsx

## Steps

### 1. When editing, adopt the file's conventions first

Find its input cells (distinct font color or fill), tab names, and formats. Write only to inputs, leave existing formulas intact, and follow its conventions over everything below.

### 2. Separate inputs from calculations

Put every assumption in its own labeled cell (ideally on an Inputs/Assumptions area) with units. Formulas reference it: `=B5*(1+$B$6)`, never `=B5*1.05`.

### 3. Color-code by cell type

Unless the file or user says otherwise: **blue text** for hardcoded inputs and scenario levers, **black** for formulas, **green** for links to other sheets, **red** for links to other files, **yellow fill** for key assumptions or cells the user must fill in.

### 4. Write formulas, never results

`=SUM(B2:B9)`, not the total computed elsewhere and typed in. The workbook must update when inputs change.

### 5. Keep formulas consistent

One formula per row, copied across all periods. A single edited cell mid-row is the commonest silent error. Guard denominators that can be zero (`=IF(C4=0,0,B4/C4)` or `IFERROR` deliberately).

### 6. Format numbers explicitly

Currency with unit in the header (`Revenue ($mm)`); negatives in parentheses; zeros as `-`; percentages stored as fractions (0.15 → 15.0%); multiples `0.0x`; years as text, not `2,024`. Every new formula cell gets a format.

### 7. Document every hardcode

A cell comment or adjacent note with the source: `Source: FY2024 10-K, p.45, Revenue note` or "Provided by user, 2025-03-04." For templates others fill in, add a short legend and one example row.

### 8. Verify twice

- **No errors:** recalculate and confirm zero `#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`, `#N/A`.
- **Right answers:** an error-free sheet can still be wrong. Before filling a grid, check 2–3 formulas against hand-calculated values; trace precedents on totals; flex an input and confirm outputs move as expected.

### 9. Prefer portable functions

Use widely supported functions (`SUMIFS`, `INDEX`/`MATCH`, `IFERROR`) when the file will be opened in multiple tools; newer dynamic-array functions may not evaluate everywhere.

## Rules

- Inputs separated, labeled, sourced, and colored.
- Formulas, not pasted results; no constants inside formulas.
- One consistent formula across each row.
- Zero formula errors at delivery.
- Spot-check correctness, not just absence of errors.
- In someone else's file, their conventions win.

## Examples

**Script-generated budget:** Python computed department totals and wrote numbers into the Total row. Rewritten as `=SUM(C3:C14)` so changes to headcount inputs flow through.

**Buried growth rate:** `=C10*1.07` across 2025–2029 hid the growth assumption; moved to a blue input `Growth %` in B4 with a source note, formulas now `=C10*(1+$B$4)`.

**Silent error:** Year-4 margin used `=D20/D18` while other years used row 19; error-free, wrong. Caught by the consistency check.

## Common Mistakes

- **Hardcoding computed values** into the sheet.
- **Magic numbers inside formulas.**
- **Percentages stored as whole numbers** (15 shown as 1500%).
- **One-off formula edits** mid-row.
- **Declaring success on "no errors"** without checking values.
- **Reformatting someone's model** to your own conventions.

## When NOT to Use

- Building a full three-statement model — use `write-financial-model`, which applies these conventions to that structure.
- Data-only exports or lists with no calculations.
- Database-backed analytics where a BI tool, not a spreadsheet, is the right home.

This is educational content, not financial advice. Consult a licensed financial advisor for personal decisions.
