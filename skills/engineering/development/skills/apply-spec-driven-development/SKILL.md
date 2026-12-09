---
name: apply-spec-driven-development
description: Use when starting a feature, project, or significant change — especially one an AI coding agent will implement — and requirements live only in chat messages or someone's head, so the agent or team guesses at behavior, drifts from intent, and nobody can check the result against an agreed definition.
source: GitHub Spec Kit (github/spec-kit, 2025) — spec-driven development for AI agents; Amazon Kiro spec workflow (2025); Barry Boehm, "Software Engineering Economics" (1981) — cost of late requirement defects; Addy Osmani agent-skills (spec-driven-development) and Matt Pocock skills (to-spec, implement-spec), MIT
tags: [spec-driven-development, requirements, ai-coding-agents, acceptance-criteria, living-specification, planning]
related: [write-tech-spec, write-prd, plan-vertical-slice-tasks, apply-adversarial-design-review, apply-test-driven-development, design-agent-context]
---

# Apply Spec-Driven Development

Write a short, reviewable specification — goal, behavior, acceptance criteria, constraints, out-of-scope — before implementation, keep it in the repository as the source of truth, and implement and verify against it.

## Why This Is Best Practice

**Adopted by:** GitHub's open-source Spec Kit and Amazon's Kiro IDE (both 2025) make "specify → plan → tasks → implement" the core workflow for AI coding agents; agent-workflow collections (Addy Osmani's agent-skills, Matt Pocock's to-spec/implement-spec) use the same sequence. Written specs and design docs before significant work are long-standing practice at companies such as Google (design docs) and Amazon (PR/FAQ, `write-prfaq`).
**Impact:** Boehm's software-economics research found that requirement defects cost far more to fix the later they are found — often an order of magnitude more after release than during requirements. For AI agents, a written spec with acceptance criteria turns vague intent into checkable targets, reducing drift and rework across sessions.
**Why best:** The alternative — "vibe coding" from chat prompts — leaves requirements implicit, so agents fill gaps with guesses and the result can't be verified against anything. A living spec gives humans a cheap place to correct direction and gives agents a stable source of truth.

Sources: github/spec-kit documentation (2025); Kiro documentation, "Specs" (2025); Boehm, "Software Engineering Economics" (Prentice Hall, 1981); addyosmani/agent-skills `spec-driven-development`; mattpocock/skills `to-spec`, `implement-spec`

## Steps

### 1. Capture intent

Write the goal and the user or business problem in a few sentences: who needs what, and why now.

### 2. Specify behavior

| Section | Content |
|---------|---------|
| Behavior | What the system does, as user-visible scenarios (e.g., Given/When/Then) |
| Acceptance criteria | Checks that prove each behavior works |
| Constraints | Performance, security, compatibility, conventions to follow |
| Out of scope | What this change deliberately does not do |
| Open questions | Decisions still needed, with owner |

Keep it short — one to two pages for most features.

### 3. Review and challenge before coding

Have the decision-maker review it; stress-test it for gaps and edge cases (`apply-adversarial-design-review`). Resolve open questions or mark them explicitly.

### 4. Plan and break down

Derive a technical plan (`write-tech-spec` for larger changes) and vertical-slice tasks that each map to acceptance criteria (`plan-vertical-slice-tasks`).

### 5. Implement against the spec

Point the agent or developer at the spec file; write tests from the acceptance criteria first where practical (`apply-test-driven-development`).

### 6. Verify and keep the spec alive

Check every acceptance criterion against the real result. When requirements change, update the spec first, then the code — the spec stays the source of truth in the repository.

## Rules

- No significant implementation without a reviewed spec.
- Every behavior has acceptance criteria.
- State out-of-scope and open questions explicitly.
- Keep the spec in the repository, short and current.
- Change the spec before changing direction in code.
- Verify against the acceptance criteria, not impressions.

## Examples

**"Team invites" feature built with an AI agent:** `specs/team-invites.md` defines scenarios (admin invites by email; invite expires after 7 days; existing users join directly), acceptance criteria for each, constraints (rate-limit 20 invites/hour), out of scope (bulk CSV invites), and one open question (SSO teams?) resolved by the PM. Tasks are generated per scenario; the agent implements each against its criteria; review checks the criteria list item by item.

## Common Mistakes

- **Specs as essays:** long documents nobody reads.
- **No acceptance criteria:** "done" is subjective.
- **Spec abandoned after coding starts:** code and spec diverge.
- **Implementation details in place of behavior:** the spec dictates how, not what.
- **Open questions hidden:** the agent guesses.

## When NOT to Use

- Small bug fixes or obvious one-line changes.
- Exploratory work to discover what to build — prototype first (`apply-throwaway-prototyping`).
- Detailed technical design for cross-team systems — use `write-tech-spec` after the spec.
