---
name: write-epic-hypothesis
description: Use when a large initiative or epic is about to enter the roadmap or delivery as a feature to build, with no stated user, expected outcome, or way to tell whether it worked — and the team needs to frame it as a bet that can be validated or killed early.
source: Jeff Gothelf & Josh Seiden, "Lean UX" 3rd ed. (2021) hypothesis statement; Scaled Agile Framework, "Epic Hypothesis Statement" (SAFe 6.0); Eric Ries, "The Lean Startup" (2011); deanpeters/Product-Manager-Skills epic-hypothesis (CC BY-NC-SA 4.0)
tags: [epic-hypothesis, hypothesis-driven-development, lean-ux, product-manager, outcome-metrics, validated-learning]
related: [run-assumption-mapping, design-experiment, apply-lean-startup-methodology, design-now-next-later-roadmap, write-prd, apply-story-splitting-patterns]
---

# Write an Epic Hypothesis

Frame an epic as a falsifiable "if we … for … then … we will know when …" statement, attach the smallest experiments that could disprove it, and set the validation measures and decision rule before committing a full delivery effort.

## Why This Is Best Practice

**Adopted by:** The hypothesis statement is central to Lean UX (Gothelf & Seiden) and SAFe requires an Epic Hypothesis Statement for every portfolio epic; hypothesis-driven development is standard practice at product organizations that follow Lean Startup and continuous discovery.
**Impact:** Framing work as a bet with a pre-agreed success signal lets teams stop or pivot initiatives early instead of finishing features nobody uses, and moves review conversations from "did we ship?" to "did it work?".
**Why best:** A feature description cannot be wrong, so it cannot teach you anything; a hypothesis with a measure and a threshold can be falsified, which is what makes learning — and killing bad bets — possible.

Sources: Gothelf & Seiden, *Lean UX* 3rd ed. (2021); Scaled Agile, SAFe "Epic" article; Ries, *The Lean Startup* (2011)

## Steps

### 1. Gather context first

Know the target user, the problem evidence, and the business outcome the epic should move. If you have no evidence of the problem, do discovery before writing the hypothesis.

### 2. Draft the hypothesis

```
If we [build / change this]
for [specific persona or segment]
then we will [achieve this user outcome or job-to-be-done],
which will move [business outcome].
We will know we are right when [measurable signal] reaches [threshold] within [time window].
```

The action must be specific enough to build; the persona must be narrow enough to observe; the outcome must be a change in behavior, not a delivery.

### 3. Choose leading and lagging measures

Pick one leading indicator you can see in days or weeks (adoption, task completion, repeat use) and one lagging indicator tied to the business outcome (retention, revenue, cost). Write the baseline next to each.

### 4. Set the decision rule in advance

State what result means persevere, pivot, or stop. Agree on it with stakeholders before any data comes in, so the result cannot be reinterpreted afterward.

### 5. Design tiny acts of discovery

List the cheapest experiments that could falsify the riskiest part of the hypothesis before full build: a prototype test with five users, a fake-door link, a concierge run, a data pull. Each should take days, not sprints.

### 6. Attach it to the epic and revisit

Put the hypothesis at the top of the epic. Review it at each milestone; when the signal arrives, record the decision and what was learned.

## Rules

- One epic, one primary hypothesis; secondary hypotheses get their own statements.
- The success signal must be observable behavior or a business metric, never "feature shipped".
- Thresholds and time windows are set before the experiment, not after.
- Run at least one cheap falsification test before committing the full build.
- A disproved hypothesis is a result — record it and stop or pivot.

## Examples

**Usage alerts for account admins.** "If we send usage-based alerts at 80% of plan limits for account admins, then they will upgrade or adjust before overage, which will reduce overage-related support tickets. We will know we are right when 30% of alerted admins act within 7 days and overage tickets fall versus the prior quarter." A fake-door "set alert" link ran for two weeks first to check demand.

**Self-serve onboarding epic.** The team agreed that if fewer than a set share of trial accounts completed setup without help in the first cohort, they would stop and interview users rather than build more steps. The first cohort missed, and interviews redirected the epic toward importing existing data.

## Common Mistakes

- **Restating the feature** as the outcome ("then users will have dashboards").
- **Vague measures** like "improved engagement" with no baseline or threshold.
- **Moving the goalposts** after results arrive.
- **Skipping cheap tests** and treating the full build as the experiment.
- **Writing the hypothesis after the decision is made**, as decoration.

## When NOT to Use

- Small, low-risk work items — a well-written user story is enough (`write-user-story`).
- Designing the statistics of a controlled A/B test — use `design-experiment`.
- Ranking which assumptions inside the hypothesis to test first — use `run-assumption-mapping`.
