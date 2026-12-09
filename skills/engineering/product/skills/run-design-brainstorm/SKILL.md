---
name: run-design-brainstorm
description: Use when someone has an idea for a feature, product, tool, or project — often with an AI agent ready to start building — but the goal, constraints, and approach are still fuzzy, and jumping straight to code would bake in guesses about what they actually want.
source: Ellen Gottesdiener, "Requirements by Collaboration" (2002); IDEO / Stanford d.school design thinking (diverge-then-converge); Design Council, "Double Diamond" (2005); obra/superpowers (brainstorming), MIT
tags: [brainstorming, requirements-discovery, design-dialogue, ideation, ai-coding-agents, collaborative-design]
related: [apply-spec-driven-development, apply-design-thinking, apply-throwaway-prototyping, apply-adversarial-design-review, write-implementation-plan, apply-active-questioning-technique]
---

# Run Design Brainstorm

Turn a rough idea into an agreed design through a short collaborative dialogue: learn what they know, ask one specific question at a time, lay out 2–3 approaches with trade-offs, show rather than tell, play the design back, and only then write it down.

## Why This Is Best Practice

**Adopted by:** Collaborative requirements workshops (Gottesdiener), the diverge-then-converge structure of design thinking (IDEO, Stanford d.school) and the Design Council's Double Diamond are standard ways to move from a vague idea to a defined solution. obra's Superpowers makes this dialogue mandatory before any AI agent builds something new.
**Impact:** Requirements misunderstandings are among the most expensive defects, because they're discovered late (Boehm's software economics); a short design dialogue surfaces the real goal, constraints and preferences before work starts. Comparing several approaches before choosing reduces fixation on the first idea, as parallel-prototyping research shows (Dow et al., 2010).
**Why best:** The alternatives — building from a one-line request, or interrogating the person with a long questionnaire — either encode guesses or exhaust them. A focused, one-question-at-a-time conversation with concrete options gets to a design they recognize as theirs.

Sources: Gottesdiener, "Requirements by Collaboration" (Addison-Wesley, 2002); Design Council, "The Double Diamond" (2005); Dow et al., ACM TOCHI 17(4) (2010); Boehm, "Software Engineering Economics" (1981); obra/superpowers `brainstorming`

## Steps

### 1. Look before you ask

Read what already exists — the codebase, docs, previous discussions — so questions build on what's known instead of asking for it.

### 2. Get them describing the why

Start with open questions about what they want and why: who it's for, what problem it solves, what success looks like. Ask one question per message, specific to what they've said.

### 3. Cover the ground that shapes the design

Constraints (time, budget, platforms), existing systems it must fit, must-haves vs nice-to-haves, and what's explicitly out of scope. Treat this as territory to cover, not a script to read.

### 4. Lay out 2–3 approaches

Describe distinct options with trade-offs (effort, risk, flexibility) and a recommendation. Let them choose or combine.

### 5. Show, don't just tell

Use sketches, examples, mock outputs or a quick spike (`apply-throwaway-prototyping`) when seeing would help more than reading.

### 6. Play it back and size it

Summarize the design in sections and confirm each: goal, behavior, approach, scope. Size the work; if it's large, split it into phases.

### 7. Write it down and hand off

Capture the agreed design as a short spec (`apply-spec-driven-development`), stress-test it if stakes are high (`apply-adversarial-design-review`), then plan implementation (`write-implementation-plan`).

## Rules

- Read existing context before asking questions.
- One specific question at a time.
- Understand why before discussing how.
- Offer 2–3 real approaches with trade-offs and a recommendation.
- Confirm the design by playing it back in sections.
- No building until the design is agreed and written.

## Examples

**"I want a dashboard for our support team."** Looking first: the ticket system has an API and existing metrics. Questions, one at a time: what decision should the dashboard help them make? (staffing for the next shift), who looks at it and when? (team leads at 8 a.m.), what's out of scope? (agent performance rankings). Approaches: (A) embed charts in the existing ticket tool, (B) a standalone page with a daily email, (C) a Slack summary — recommend B. A mock screenshot confirms the layout. The playback is approved, a one-page spec written, then the plan.

## Common Mistakes

- **Building from the first sentence:** solving the wrong problem.
- **Question dumps:** ten questions at once, shallow answers.
- **Asking what you could have read.**
- **Only one option:** the first idea wins by default.
- **No playback:** misunderstandings surface after building.

## When NOT to Use

- Clear, small, well-specified changes — just do them.
- Formal user research with many participants — use `apply-design-thinking` and research skills.
- Stress-testing an already-agreed design — use `apply-adversarial-design-review`.
