---
name: apply-adversarial-design-review
description: Use when a plan, design, spec, or significant code change feels finished but hasn't been seriously challenged — before committing to it, merging it, or handing it to an AI agent to implement — and you want its gaps, unstated assumptions, and failure modes found now by deliberate questioning and a fresh-context critic.
source: Michael Fagan, "Design and code inspections to reduce errors in program development," IBM Systems Journal (1976); University of Foreign Military and Cultural Studies, "The Red Team Handbook" (US Army, 2019); Gary Klein, "Performing a Project Premortem," Harvard Business Review (2007); Matt Pocock skills (grill-me, grilling), pstack (interrogate), and Addy Osmani agent-skills (doubt-driven-development), MIT
tags: [adversarial-review, red-teaming, design-review, plan-stress-test, ai-agents, assumption-testing]
related: [apply-premortem, apply-devils-advocate-technique, review-pull-request, apply-spec-driven-development, review-argument-soundness, apply-critical-thinking-review]
---

# Apply Adversarial Design Review

Stress-test a plan or change in two passes: first interrogate it branch by branch until every decision is resolved, then have a reviewer with fresh context — another person or a separate AI session — try to break it.

## Why This Is Best Practice

**Adopted by:** Formal inspections (Fagan at IBM) became standard in high-reliability software; red teaming is institutionalized in the US military (Red Team Handbook), intelligence analysis and cybersecurity; premortems (Klein) are used widely in product and project planning. Agent-workflow collections apply the same idea to AI work: Pocock's "grill" skills interrogate plans relentlessly, pstack's interrogate and Osmani's doubt-driven development send decisions to a fresh-context adversarial reviewer.
**Impact:** Fagan reported that design and code inspections at IBM caught a large majority of defects before testing and substantially increased productivity by reducing rework. Klein's premortem builds on research showing that imagining an outcome has already happened ("prospective hindsight") increases people's ability to identify reasons for it by about 30% (Mitchell, Russo & Pennington, 1989). Fresh reviewers aren't anchored on the author's reasoning, so they find what the author can't see.
**Why best:** The alternatives — self-review or polite approval — are anchored on the author's assumptions and miss the same blind spots. Structured interrogation plus an independent adversary finds gaps while they're cheap to fix.

Sources: Fagan, IBM Systems Journal 15(3) (1976); UFMCS, "The Red Team Handbook" v9 (2019); Klein, HBR (Sept 2007); Mitchell, Russo & Pennington, "Back to the future: Temporal perspective in the explanation of events," J. Behavioral Decision Making 2(1) (1989); mattpocock/skills `grill-me`, `grilling`; backnotprop/pstack `interrogate`; addyosmani/agent-skills `doubt-driven-development`

## Steps

### 1. State what's being reviewed and what "broken" means

The plan, spec or diff, its goal, and the properties it must keep (correctness, security, performance, user outcome).

### 2. Pass 1 — interrogate branch by branch

Walk the design's decision tree one question at a time; don't move on until each is answered:
- What happens when this input is missing, huge, malformed or duplicated?
- What if this step fails halfway? Is it retried? Is that safe?
- Who else depends on this? What changes for them?
- Why this approach over the obvious alternative?
- What are we assuming that we haven't verified?
Record answers as decisions (spec updates, ADRs); mark unknowns as open questions.

### 3. Pass 2 — fresh-context adversary

Give an independent reviewer only the artifact and its goal — not your reasoning — and ask them to find ways it fails. For AI work, use a new session or subagent (optionally a different model) prompted to attack, not approve. Ask for concrete failure scenarios, not general opinions.

### 4. Add a premortem for plans

"It's six months later and this failed. Why?" List reasons independently, then discuss (`apply-premortem`).

### 5. Triage findings

For each finding: real or not (verify with a test or evidence), severity, and fix now / accept with reason / track. Don't argue findings away without evidence.

### 6. Scale effort to stakes

Full two-pass review for irreversible or high-impact changes; a short interrogation for routine ones.

## Rules

- Interrogate one decision at a time until resolved.
- Reviewers get the artifact, not the author's reasoning.
- Ask for concrete failure scenarios.
- Verify findings with evidence before accepting or rejecting.
- Record resolved decisions where future readers will find them.
- Scale depth to reversibility and impact.

## Examples

**Plan to migrate sessions from cookies to tokens:** Interrogation surfaces three unresolved branches: token revocation on logout, mobile app versions that still send cookies, and clock-skew on expiry. A fresh-context reviewer, given only the plan, finds that refresh tokens are stored in localStorage (XSS exposure). Fixes: server-side revocation list, dual-support period with a deprecation plan, httpOnly cookie for refresh tokens.

## Common Mistakes

- **Friendly review:** approval without challenge.
- **Sharing your reasoning with the reviewer:** they inherit your blind spots.
- **Batching all questions:** shallow answers, unresolved branches.
- **Dismissing findings without testing them.**
- **Heavy review on trivial changes:** process fatigue.

## When NOT to Use

- Small, easily reversible changes — a normal review suffices.
- Reviewing a finished PR line by line — use `review-pull-request`.
- Evaluating claims from a party with motive to mislead — use `apply-adversarial-verification`.
