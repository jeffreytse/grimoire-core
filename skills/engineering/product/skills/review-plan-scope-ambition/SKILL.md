---
name: review-plan-scope-ambition
description: Use when a product or feature plan needs a founder- or CEO-level challenge before engineering commits — is this the right problem, is the scope too timid or too bloated, what would the ideal version look like in a year — and you need to choose deliberately whether to expand, selectively expand, hold, or reduce scope.
source: Garry Tan / Y Combinator founder-mode review practices; Amazon "Working Backwards" PR/FAQ (Colin Bryar & Bill Carr, 2021); Ryan Singer, "Shape Up" (Basecamp, 2019) — appetite and scope hammering; Clayton Christensen, jobs to be done; garrytan/gstack plan-ceo-review (MIT)
tags: [product-strategy, scope-management, plan-review, founder-mode, product-vision, prioritization]
related: [review-engineering-plan, apply-yagni-principle, run-idea-refinement, apply-jobs-to-be-done, apply-one-way-two-way-door-test]
---

# Review Plan Scope Ambition

Challenge the plan's premise, map what already exists that could be leveraged, describe the ideal end state a year out, compare real alternatives, then pick one explicit scope mode — expansion, selective expansion, hold, or reduction — and record what is in, out, and deferred.

## Why This Is Best Practice

**Adopted by:** Amazon's Working Backwards starts from the ideal customer outcome before scoping; Basecamp's Shape Up fixes appetite and hammers scope to fit; YC partners routinely push founders to question premises and think bigger or smaller. gstack's `/plan-ceo-review` makes the scope mode an explicit choice.
**Impact:** Plans often inherit their scope by default — either timid increments that don't move outcomes or bloated bundles that never ship. Forcing a premise check and an explicit scope mode turns scope into a decision with stated tradeoffs.
**Why best:** The alternatives — rubber-stamping the plan or debating features one at a time — avoid the real question of what outcome justifies the effort. A structured ambition review aligns scope with impact before engineering time is spent.

Sources: Bryar & Carr, *Working Backwards* (2021); Singer, *Shape Up* (2019); Christensen et al., *Competing Against Luck* (2016); garrytan/gstack

## Steps

### 1. Premise challenge

Who has the problem, how badly, and how do we know? What happens if we do nothing?

### 2. Existing leverage

What code, data, distribution, or features already exist that this could build on?

### 3. Dream state

Describe the ideal outcome in 12 months (a short press-release-style paragraph). How far does this plan get toward it?

### 4. Alternatives

At least three genuinely different approaches, including "do something else entirely," with cost and outcome.

### 5. Choose the scope mode

| Mode | When |
|------|------|
| Expansion | Plan is too timid for a big opportunity |
| Selective expansion | Add one or two high-leverage pieces |
| Hold | Scope is right; tighten execution |
| Reduction | Too big; cut to the core that proves value |

### 6. Look ahead in time

What will we regret in 6 months — tech debt, missing data, irreversible choices?

### 7. Record

In-scope, out-of-scope, deferred (with owners), and the reason for the mode chosen.

## Rules

- Question the premise before the plan.
- Always consider "do something else."
- Make the scope mode explicit.
- Write down what's out and deferred.
- Optimize for the 6–12 month outcome, not this sprint.

## Examples

**"Add CSV export" plan:** Premise check: customers export to build weekly reports in spreadsheets. Dream state: reports arrive automatically. Mode: selective expansion — ship CSV export plus a scheduled email of the same report; defer a full report builder. Usage of the scheduled report exceeded manual export within a month.

## Common Mistakes

- **Accepting inherited scope.**
- **Expansion without appetite** or deadline.
- **No "do nothing" or "do else" alternative.**
- **Implicit cuts** nobody recorded.
- **Confusing ambition with feature count.**

## When NOT to Use

- Technical soundness review — use `review-engineering-plan`.
- Raw idea generation — use `run-idea-refinement`.
- Small bug fixes and chores.
