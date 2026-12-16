---
name: audit-design-debt
description: Use when a product has drifted visually and structurally over years of shipping — three button styles doing the same job, legacy screens that predate the design system, navigation patched with new items, known accessibility failures nobody owns — and the team needs to see the debt, size it, and decide what to pay down first instead of arguing case by case.
source: Ward Cunningham, "The WyCash Portfolio Management System" (OOPSLA 1992) — the debt metaphor; Brad Frost, "Interface Inventory" (2013) and "Atomic Design" (2016); Nielsen Norman Group, "UX Debt — How to Identify, Prioritize, and Resolve" (Kaley, 2021); W3C, WCAG 2.2 (2023); owl-listener/designer-skills design-debt-audit (MIT)
tags: [design-debt, interface-inventory, design-system, ux-consistency, prioritization, designer, remediation-plan]
related: [audit-technical-debt, audit-accessibility, audit-usability, apply-prioritization-framework, plan-incremental-ui-redesign]
---

# Audit Design Debt

Inventory every place the shipped product deviates from the standard it should meet, classify and size each item, and turn the result into a living debt register with a prioritized paydown plan.

## Why This Is Best Practice

**Adopted by:** The interface inventory (Brad Frost) is the standard first step of design-system programs at companies from startups to large enterprises; NN/g teaches UX-debt registers as a routine practice; Cunningham's debt metaphor is the shared vocabulary engineering already uses to negotiate paydown time.
**Impact:** Undocumented inconsistency compounds — every new feature copies whichever variant the designer happened to find, so the number of variants grows with each release. A visible inventory converts vague "the UI feels messy" complaints into a countable list leadership can fund.
**Why best:** Ad-hoc fixes chase whatever is most annoying this week; a full redesign throws away working UI and stalls delivery. An audit with a register lets the team pay down the highest-harm items incrementally while shipping.

Sources: Cunningham (1992); Frost, "Interface Inventory" (bradfrost.com, 2013), *Atomic Design* (2016); NN/g, "UX Debt" (2021); W3C WCAG 2.2

## Steps

### 1. Fix the scope and the standard

Pick one scope (whole product, one area, one platform). Name the reference standard each item is judged against: current design system, brand guidelines, WCAG 2.2 AA, platform conventions. Debt is a gap from a standard — without one, the audit becomes taste.

### 2. Build the interface inventory

Screenshot every screen and state in scope and group them by component type (buttons, inputs, modals, cards, empty states, navigation). Laying all variants of one component side by side is what makes the drift visible.

### 3. Classify each item

Tag every finding with:
- **Category** — visual inconsistency, structural (patterns that no longer fit the IA), accessibility, documentation (specs that don't match build), implementation (hard-coded values instead of tokens, platform divergence without reason)
- **Severity** — critical (blocks users, WCAG failure, legal or trust risk), moderate (inconsistent or outdated), minor (polish)
- **Frequency** — instance count and the flows it appears in
- **Reach** — how many users hit it (use analytics for traffic per screen)
- **Effort** — low / medium / high, estimated with engineering

### 4. Prioritize by harm per unit of effort

Rank by (severity × reach) ÷ effort. Critical accessibility items jump the queue regardless of score. Areas scheduled for redesign within the next cycle are marked "deferred — resolved by redesign" rather than fixed twice.

### 5. Group into a paydown plan

- **Quick wins** — token swaps, label fixes, removing duplicate variants
- **Structural projects** — need design and engineering time; go on the roadmap with an owner
- **Accessibility backlog** — critical now, moderate on a rolling schedule
- **Accepted debt** — documented, with the reason and a revisit date

### 6. Keep a living register

One row per item: description, category, severity, affected screens, owner, status (open / in progress / resolved / deferred), target milestone. Review it in a recurring design-ops slot and add new debt the moment it is knowingly incurred ("shipped without empty state, ticket #").

## Rules

- Judge against a named standard, never personal preference.
- Count instances — "inconsistent buttons" is not a finding; "11 button variants across 34 screens" is.
- Accessibility failures are severity-critical by default.
- Record deliberately incurred debt at the time it is taken on.
- The register is maintained, not a one-time report.

## Examples

**SaaS dashboard:** Inventory found 9 modal variants, 4 date-picker implementations, and 212 hard-coded hex values. Quick-win sprint replaced hex values with tokens and collapsed modals to 2 variants; date pickers became a structural project owned by the platform team.

**Checkout:** Audit tagged an error state that relied on red text only (WCAG 1.4.1 failure) on the highest-traffic flow — fixed first despite low effort score ranking elsewhere.

## Common Mistakes

- **Auditing without a standard** — findings become opinion and get dismissed.
- **Fixing everything at once** — stalls delivery and loses sponsorship.
- **No owners** — a register without owners is a graveyard.
- **Ignoring documentation debt** — specs that disagree with production recreate the debt next quarter.
- **Polishing low-traffic areas** while high-traffic flows stay broken.

## When NOT to Use

- A single new screen needs review before shipping — use `review-ui-before-delivery`.
- The problem is code-level structure, not the user-facing interface — use `audit-technical-debt`.
- The team has already decided to replace the product wholesale — plan the redesign instead (`plan-incremental-ui-redesign`).
