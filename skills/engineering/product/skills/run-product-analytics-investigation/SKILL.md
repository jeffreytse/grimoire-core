---
name: run-product-analytics-investigation
description: Use when a product decision needs evidence of what customers actually do rather than what they say — a feature's adoption is in question, a metric moved and nobody knows why, or someone is about to cite a dashboard number — and the answer must come from product usage data.
source: Alistair Croll & Benjamin Yoskovitz, "Lean Analytics" (O'Reilly, 2013); Ron Kohavi, Diane Tang & Ya Xu, "Trustworthy Online Controlled Experiments" (Cambridge, 2020) — data-quality and sample-ratio checks; US Intelligence Community, ICD 203 "Analytic Standards" (2015) — distinguishing evidence, assumptions, and judgments; deanpeters/Product-Manager-Skills usage-data-investigation (CC BY-NC-SA 4.0)
tags: [product-analytics, funnel-analysis, cohort-analysis, segmentation, product-manager, evidence-labeling, data-quality]
related: [design-kpi-dashboard, audit-marketing-funnel, design-north-star-metric, design-experiment, run-user-interview, write-research-synthesis]
---

# Run a Product Analytics Investigation

Start from one decision-shaped question, verify the tracking before trusting it, look through funnel, cohort, and segment lenses, label every finding as Fact, Inference, or Assumption, and hand the "why" to qualitative research.

## Why This Is Best Practice

**Adopted by:** Funnel, cohort, and segment analysis are the standard toolkit in *Lean Analytics* and in product analytics practice at consumer and SaaS companies; data-trust checks before analysis are a core theme of Kohavi et al.'s experimentation work at Microsoft, Google, and LinkedIn. Separating evidence from inference and assumption is codified in intelligence analytic standards (ICD 203).
**Impact:** Prevents the most common analytics failures — reading broken instrumentation as behavior, averages that hide divergent segments, and correlations sold as causes — which otherwise send roadmaps after the wrong problem.
**Why best:** Dashboard-first browsing finds whatever pattern is most visible, not what the decision needs. A question-first, verified, labeled investigation produces conclusions a skeptical reader can audit.

Sources: Croll & Yoskovitz, *Lean Analytics* (2013); Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments* (2020); ODNI, ICD 203 (2015)

## Steps

### 1. Frame one question tied to a decision

"Should we keep investing in bulk export?" becomes "What share of active accounts used bulk export in the last 60 days, and do they retain differently?" Write the decision the answer feeds and what result would change it.

### 2. Check the data before believing it

- Is the event defined the way you think (what fires it, on which platforms)?
- Did tracking change during the window (release, SDK upgrade, consent banner)?
- Are bots, internal users, and test accounts excluded?
- Do counts reconcile with a second source (billing, database)?
Record any gap as a caveat; if the data cannot answer the question, stop and say so.

### 3. Look through three lenses

| Lens | Question | Watch for |
|------|----------|-----------|
| **Funnel** | Where do people stop? | Step definitions, time windows, re-entry |
| **Cohort** | Did something change for people who started at different times? | Compare cohorts by signup/exposure date, not calendar totals |
| **Segment** | Who behaves differently? | Plan, size, platform, acquisition channel, role |

Always show counts alongside rates — "50% conversion" on 6 users is not a finding.

### 4. Label every finding

- **Fact** — directly observed in verified data ("312 of 2,040 active accounts used export").
- **Inference** — a reasoned interpretation of facts ("export users retain better, possibly because they are larger accounts").
- **Assumption** — believed but not shown ("users export to share with finance").
Never promote an inference to a fact in the summary.

### 5. Separate correlation from cause

If a behavior correlates with retention, list confounders (account size, tenure, plan). Causal claims need an experiment (`design-experiment`) or at least a controlled comparison.

### 6. Name what people must answer

Analytics shows what and how many; it rarely shows why. List the questions only interviews or observation can answer, and route them to `run-user-interview`.

### 7. Hand back

Deliver: the question, data caveats, labeled findings, confidence, and the recommended next step for the decision.

## Rules

- Question first, dashboard second.
- Verify tracking before analysis.
- Counts with every rate; segments before averages.
- Every claim labeled Fact, Inference, or Assumption.
- No causal language without a causal design.
- Never invent or estimate a number the data did not produce.

## Examples

**Feature retirement debate:** Leadership wants to cut a reporting module. Investigation shows 9% of accounts use it (fact), but they are disproportionately enterprise (fact), so cutting it risks high-value churn (inference). Follow-up interviews are scheduled with five enterprise users before deciding.

**Activation drop:** Week-1 activation fell sharply. The data check reveals a release changed when the "project_created" event fires on mobile; corrected numbers show a small dip concentrated in one acquisition channel.

## Common Mistakes

- **Starting with a dashboard** and narrating whatever moved.
- **Trusting untested tracking** after a release or SDK change.
- **Averages that hide segments** moving in opposite directions.
- **Rates without counts.**
- **Stopping at the number** without asking what people must explain.

## When NOT to Use

- Defining the metrics a team should track ongoing — use `design-kpi-dashboard` or `design-north-star-metric`.
- Testing whether a change causes an effect — use `design-experiment`.
- Understanding motivations — use `run-user-interview`.
