---
name: write-implementation-plan
description: Use when a spec or agreed design for a multi-step coding task exists and someone — a developer or an AI agent, possibly with no context on the codebase — is about to implement it, and the plan is vague ("add the feature, write tests") instead of naming files, steps, tests, and how each step is checked.
source: Kent Beck, "Test-Driven Development by Example" (2002) — small steps; Hunt & Thomas, "The Pragmatic Programmer" (2019); obra/superpowers (writing-plans, executing-plans), MIT
tags: [implementation-plan, task-planning, ai-coding-agents, test-first, small-steps, developer-handoff]
related: [apply-spec-driven-development, plan-vertical-slice-tasks, apply-test-driven-development, apply-subagent-driven-development, write-agent-handoff, apply-git-worktree-isolation]
---

# Write Implementation Plan

Turn a spec into a plan an implementer with no prior context could follow: a header with goal and architecture, a file map, and right-sized tasks broken into small steps — each one action with exact paths, commands and an expected, checkable result.

## Why This Is Best Practice

**Adopted by:** Beck's test-driven development works in very small, verified steps; detailed implementation plans are standard when handing work to another engineer or contractor. obra's Superpowers makes a written implementation plan the bridge between design and execution for AI agents, with bite-sized steps and explicit verification.
**Impact:** Small steps with immediate verification localize errors to the most recent change, which Beck describes as the source of TDD's confidence and speed. For AI agents, a plan with exact paths, commands and expected outcomes removes guesswork, keeps each step checkable, and lets work resume cleanly after context resets.
**Why best:** The alternatives — vague task lists or "implement the spec" — leave the implementer to rediscover the codebase and invent the sequence, leading to drift and large unverified changes. A precise plan front-loads thinking where it's cheapest and makes progress measurable.

Sources: Beck, "Test-Driven Development: By Example" (Addison-Wesley, 2002); Hunt & Thomas, "The Pragmatic Programmer" (2019); obra/superpowers `writing-plans`, `executing-plans`

## Steps

### 1. Check scope

Confirm the spec is agreed (`apply-spec-driven-development`). If the work spans independent subsystems, write separate plans.

### 2. Write the header

**Goal** (one sentence), **Architecture** (2–3 sentences on approach), **Tech stack** (key libraries and versions), and where the spec lives.

### 3. Map the files

List files to create and modify, with one line on each file's responsibility. Respect existing structure and conventions.

### 4. Right-size the tasks

Break the work into tasks that each deliver a verifiable behavior (`plan-vertical-slice-tasks`) — small enough to implement and review in one sitting.

### 5. Break tasks into small steps

Each step is one action with a checkable result, typically:
1. Write the failing test (exact file and test code or description).
2. Run it and confirm it fails (exact command, expected failure).
3. Write the minimal implementation (file, function).
4. Run the test and confirm it passes (command, expected output).
5. Commit (message).

Include exact paths, commands and expected output; don't leave "figure out where this goes" to the implementer.

### 6. Note risks and verification

List edge cases, migrations, and anything requiring human decision. End with the full verification: complete test suite, lint, type check, manual check.

### 7. Save and execute

Save the plan in the repository (e.g., `docs/plans/YYYY-MM-DD-feature.md`). Execute task by task — inline with review checkpoints, or with fresh subagents (`apply-subagent-driven-development`) — updating the plan if reality differs.

## Rules

- Every plan starts with goal, architecture and tech stack.
- List files and their responsibilities.
- Each step is one action with an expected, checkable result.
- Give exact paths and commands.
- Test first where practical; commit after each completed task.
- Save the plan in the repo and update it when things change.

## Examples

**Task 2 of "team invites" plan:** "Invite expiry. Step 1: In `tests/invites/expiry.test.ts`, add a test that an invite created 8 days ago is rejected with `InviteExpiredError`. Step 2: Run `pnpm test invites/expiry` — expect 1 failure ('InviteExpiredError is not defined'). Step 3: In `src/invites/accept.ts`, check `createdAt + 7 days < now` and throw. Step 4: Run the test — expect pass. Step 5: Commit `feat(invites): reject expired invites`."

## Common Mistakes

- **Vague steps:** "add validation" with no location or check.
- **Giant tasks:** hours of unverified change.
- **No expected outputs:** the implementer can't tell success from failure.
- **Ignoring existing structure:** new files duplicating existing modules.
- **Plan not updated:** it diverges from what was built.

## When NOT to Use

- One-line or trivial changes.
- Exploratory spikes — prototype, then plan the real work.
- High-level project scheduling across teams — use `plan-project-schedule`.
