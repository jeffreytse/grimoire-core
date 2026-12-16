---
name: run-strategy-red-team
description: Use when a PRD, roadmap, business case, or strategy is about to go to an executive review or funding decision and has only had polite feedback — reviewers nod, risks listed are generic ("execution risk"), and nobody has tried to break the specific claims the plan depends on.
source: UK Ministry of Defence, Development Concepts and Doctrine Centre, "Red Teaming Handbook" (3rd ed., 2021); Micah Zenko, "Red Team — How to Succeed by Thinking Like the Enemy" (2015); Gary Klein, "Performing a Project Premortem" (HBR, 2007); Daniel Kahneman, Dan Lovallo & Olivier Sibony, "Before You Make That Big Decision" (HBR, 2011); phuryn/pm-skills strategy-red-team (MIT)
tags: [red-teaming, strategy-review, assumption-testing, decision-quality, kill-criteria, critical-review]
related: [apply-premortem, apply-devils-advocate-technique, design-strategy-kernel, review-plan-scope-ambition, apply-confirmation-bias-mitigation]
---

# Run Strategy Red Team

Extract the load-bearing claims of a plan, steelman each, then attack the strong version; rank the resulting "fails if..." conditions by impact, likelihood, and cheapness to test, and hand back for each the evidence to get this week, a kill criterion, and the cheapest test.

## Why This Is Best Practice

**Adopted by:** Red teaming is formal doctrine in the UK Ministry of Defence (Red Teaming Handbook) and US military planning; Zenko documents its use in intelligence, security, and corporate strategy; Kahneman, Lovallo and Sibony's decision-quality checklist asks reviewers to probe the assumptions behind a recommendation rather than its presentation.
**Impact:** Plans fail on a few load-bearing assumptions (the constraint, the customer, the mechanism), not on the long tail of generic risks. Naming those early and testing the cheapest one first changes decisions while change is still cheap.
**Why best:** A premortem imagines failure and narrates causes; devil's advocacy argues one opposing case. A red team systematically attacks each critical claim *now*, ranks by testability, and ends with actions — sharper than a risk register and fairer than adversarial debate.

Sources: UK MoD DCDC, *Red Teaming Handbook* (2021); Zenko, *Red Team* (2015); Klein, HBR (2007); Kahneman, Lovallo & Sibony, HBR (2011)

## Steps

### 1. Set the frame

Agree what is being red-teamed, the decision it feeds, and the deadline. The plan owner should invite the red team; the red team reports to the decision-maker, not only to the author.

### 2. Extract every claim

List what the plan asserts as true about the customer, market, constraint, mechanism ("X will cause Y"), economics, capability, and timeline. Include implicit claims ("our sales team can sell to CIOs").

### 3. Separate load-bearing from cosmetic

A claim is load-bearing if the plan fails when it is false. Discard the rest. Usually 5–10 remain.

### 4. Steelman, then attack

For each load-bearing claim, first write the strongest case it is true, including evidence cited. Then attack that version: alternative explanations, base rates, missing segments, second-order effects, competitor responses.

### 5. Write falsifiable failure modes

Phrase each as **"Fails if ___."** — concrete and checkable. "Fails if activation, not acquisition, is the real constraint" beats "go-to-market risk."

### 6. Rank

Score each: impact if wrong × likelihood wrong × cheapness to test (high/medium/low is enough). Put the high-impact, plausibly wrong, cheap-to-check items on top — that is this week's work.

### 7. Give each top item an action

For the top 3–5: **Evidence to get this week**, **Kill criterion** (the threshold at which you stop or change course), **Cheapest test**.

### 8. Say what holds up

List claims that survived attack and why, plus what could not be assessed for lack of information. A red team that manufactures doubt is as useless as one that rubber-stamps.

## Rules

- Attack the steelman, never a strawman.
- Every failure mode is specific to this plan; no generic risk lists.
- Do not invent weaknesses; if a claim is well-supported, say so.
- Rank ruthlessly — 3–5 actionable kill-assumptions beat 20 risks.
- Red team independence: people who did not write the plan, with permission to be blunt.

## Examples

**Plan:** "Launch self-serve tier to reach 5,000 SMB customers in a year."
- Claim: SMBs will onboard without a sales call. Steelman: competitors do it; trial sign-ups exist. Attack: current trials convert only after a demo. **Fails if** fewer than 20% of trial users reach first value unassisted. Evidence this week: pull last quarter's unassisted trial funnel. Kill criterion: <10% unassisted activation. Cheapest test: turn off demo offers for one week's trials.
- Held up: pricing claim — backed by a willingness-to-pay study on 300 SMBs.

## Common Mistakes

- **Confusing it with a premortem** — narrating failure without testing claims now.
- **Attacking presentation** (slide quality) instead of logic.
- **Unranked output** that buries the cheapest decisive test.
- **Red team drawn from the author's team** with incentive to soften.
- **No follow-through** — kill criteria written but never checked.

## When NOT to Use

- The plan is final and committed; use `apply-premortem` to surface execution failure modes before launch.
- Small, reversible decisions where testing directly is cheaper than reviewing.
- Early brainstorming — red-teaming half-formed ideas kills them before they are worth testing.
