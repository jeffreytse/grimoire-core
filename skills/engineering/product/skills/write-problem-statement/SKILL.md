---
name: write-problem-statement
description: Use when a team is about to start discovery, prioritization, or a PRD and the problem is described as a missing feature, a stakeholder's preferred solution, or a vague symptom ("users don't use the CRM") — and nobody has written who is blocked, from doing what, why, and why it matters.
source: MITRE Innovation Toolkit, "Problem Framing Canvas" (MITRE Corporation, 2021); Stanford d.school, "Point of View (POV) statement" (Design Thinking Bootleg); Thomas Wedell-Wedellsborg, "Are You Solving the Right Problems?" (HBR, 2017); Jeff Gothelf & Josh Seiden, "Lean UX" (2021) problem statement; deanpeters/Product-Manager-Skills problem-statement, problem-framing-canvas (CC BY-NC-SA 4.0)
tags: [problem-statement, problem-framing, product-discovery, product-manager, customer-empathy, alignment]
related: [apply-problem-reframing, apply-opportunity-solution-tree, apply-jobs-to-be-done, write-prd, run-customer-discovery, run-assumption-mapping]
---

# Write a Problem Statement

Write a user-centered problem statement — who is blocked, what they are trying to do, what stops them, the root cause, how it feels, and why it matters to the business — after first examining your own assumptions and the solutions already anchoring the team.

## Why This Is Best Practice

**Adopted by:** Problem/point-of-view statements are a core step in design thinking (IDEO, Stanford d.school), in Lean UX, and in PRD templates at major product organizations; MITRE's Problem Framing Canvas is used across its innovation programs and published openly.
**Impact:** Teams that agree on the problem before generating solutions avoid building the stakeholder's first idea for a misdiagnosed need; a crisp statement gives prioritization, research, and PRDs a shared reference point.
**Why best:** Feature requests and symptoms hide the user, the cause, and the stakes; a structured statement forces each of those to be named and evidenced, which is what makes the problem testable and the solution space open.

Sources: MITRE Problem Framing Canvas; Stanford d.school *Bootleg*; Wedell-Wedellsborg, HBR (Jan–Feb 2017); Gothelf & Seiden, *Lean UX* (2021)

## Steps

### 1. Look inward first

Write down: the symptoms observed, what you assume causes them, the solution people are already anchored on (name it so you can set it aside), and how your team or process might be part of the problem.

### 2. Look outward — who experiences it

Identify who is affected, who benefits from the status quo, and who is left out. Gather evidence: interviews, support tickets, behavior data. Note where evidence is missing instead of filling gaps with guesses.

### 3. Draft the framing narrative

```
I am:        [persona — 3–4 defining characteristics]
Trying to:   [the outcome or job they want]
But:         [the barrier they hit]
Because:     [the root cause, as best you know]
Which makes me feel: [the emotional consequence, in their words]
```

### 4. Add context and stakes

Note constraints (regulation, budget, technical), how often and how many people hit the problem, and what it costs the business or the customer if unsolved.

### 5. Write the final statement

One or two sentences: "[Persona] needs a way to [outcome] because [root cause], which today causes [impact]." Include no solution. Then reframe it as a question: "How might we help [persona] [outcome] despite [constraint]?"

### 6. Validate it

Read it to two or three people who have the problem. If they don't recognize it, or describe a different cause, revise. Check the team can name at least three different solutions to it — if only one fits, a solution is hidden in the statement.

## Rules

- No solution, feature, or technology in the problem statement.
- One persona per statement; split if several groups have different problems.
- Root cause must be supported by evidence or labeled as a hypothesis.
- Use the customer's language for the feeling, not internal jargon.
- State why it matters — frequency, severity, and business stake.

## Examples

**"Field reps don't use the CRM; leadership wants gamification."** Looking inward exposed the gamification anchor. Interviews produced: "Field sales reps visiting 6–8 sites a day need to log visit notes while details are fresh, but the CRM requires a laptop and signal, because it was designed for desk use — so notes are reconstructed from memory on Friday, and pipeline data is a week stale." Gamification no longer fit the problem.

**Clinic scheduling.** "Clinic schedulers need to book exam rooms without conflicts, but the calendar doesn't show equipment availability, because equipment is tracked in a separate spreadsheet — causing double-bookings several times a week and patient wait times."

## Common Mistakes

- **Solution in disguise** ("users need a mobile app").
- **Generic persona** ("users", "customers").
- **Symptom as cause** ("because adoption is low").
- **No stakes** — a true but unimportant problem.
- **Never testing the statement** with people who have the problem.

## When NOT to Use

- Questioning whether the stated problem is the right one to solve at all — use `apply-problem-reframing`.
- Mapping many problems against one outcome — use `apply-opportunity-solution-tree`.
- Describing the job and its functional, emotional, and social dimensions in depth — use `apply-jobs-to-be-done`.
