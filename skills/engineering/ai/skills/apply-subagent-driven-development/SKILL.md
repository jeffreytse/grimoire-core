---
name: apply-subagent-driven-development
description: Use when executing a multi-task implementation plan with an AI coding agent that can spawn subagents — and doing every task in one long session degrades quality, mixes contexts, and lets defects pile up unreviewed until the end.
source: Anthropic, Claude Code subagents documentation and "Effective context engineering for AI agents" (2025); obra/superpowers (subagent-driven-development, executing-plans), MIT; Liu et al., "Lost in the Middle," TACL (2024)
tags: [subagents, ai-coding-agents, plan-execution, context-isolation, code-review, orchestration]
related: [plan-vertical-slice-tasks, design-agent-context, design-parallel-agent-fan-out, apply-spec-driven-development, review-pull-request, write-agent-handoff]
---

# Apply Subagent-Driven Development

Execute a plan as a controller that dispatches a fresh subagent per task with a precise brief, reviews each result (spec compliance first, then code quality) before moving on, and runs a broad review at the end.

## Why This Is Best Practice

**Adopted by:** Claude Code, Codex and other coding agents provide subagents with isolated context windows, and Anthropic's guidance recommends delegating focused tasks to subagents that return condensed results. obra's Superpowers subagent-driven-development, one of the most widely used agent-skill collections, codifies the fresh-subagent-per-task loop with review gates.
**Impact:** Model accuracy degrades as relevant information is buried in long contexts (Liu et al., 2024); giving each task a clean context with only what it needs keeps quality high across long plans. Reviewing after each task catches defects when they're small and local, instead of compounding across later tasks.
**Why best:** The alternatives — one agent session working through the whole plan, or reviewing only at the end — accumulate stale context and hidden defects. Fresh contexts plus per-task review gates trade a little orchestration overhead for consistent quality.

Sources: Anthropic, Claude Code documentation "Subagents"; Anthropic Engineering, "Effective context engineering for AI agents" (2025); Liu et al., Transactions of the ACL 12 (2024); obra/superpowers `subagent-driven-development`, `executing-plans`

## Steps

### 1. Start from a task plan

Use a written plan with small, verifiable tasks and acceptance criteria (`plan-vertical-slice-tasks`, `apply-spec-driven-development`). Work in an isolated branch or worktree (`apply-git-worktree-isolation`).

### 2. Dispatch one fresh subagent per task

Give each implementer a self-contained brief: the task, acceptance criteria, relevant file paths, conventions, how to test, and what not to touch. Don't pass the whole conversation.

### 3. Match the model to the task

Use a fast model for mechanical, well-specified tasks; a standard model for integration and debugging; the most capable model for design and difficult reviews. Specify it explicitly.

### 4. Review each task before moving on

- **Spec review:** does the change meet the task's acceptance criteria — nothing missing, nothing extra?
- **Quality review:** correctness, tests, readability, conventions (`review-pull-request`).
Send findings back to a fix subagent; escalate model tier if fixes loop repeatedly.

### 5. Keep the controller's context lean

The controller holds the plan, task status and decisions — not raw diffs or logs. Subagents return summaries.

### 6. Run continuously, decide rather than stall

Proceed through tasks without pausing for routine check-ins; make reversible rulings and record them; escalate only irreversible or direction-changing decisions to the human.

### 7. Finish with a broad review

After all tasks, review the full change set for integration issues, run the whole test suite, and write the PR description (`write-pull-request-description`).

## Rules

- One fresh subagent per task, with a self-contained brief.
- Review spec compliance before code quality.
- Don't start the next task until the current one passes review.
- The controller keeps status and decisions, not raw output.
- Escalate only irreversible or direction-changing decisions.
- Finish with a whole-change review and full test run.

## Examples

**Plan with 8 tasks for "team invites":** Controller dispatches task 1 (invite model + migration) to a fast model with paths and the acceptance test; spec review finds a missing expiry column; a fix subagent adds it; quality review passes. Tasks 2–8 follow the same loop. The final review catches an N+1 query across tasks 3 and 6; fixed before the PR is opened.

## Common Mistakes

- **Passing the whole history to each subagent:** context bloat returns.
- **Skipping per-task review:** defects compound.
- **Quality review before spec review:** polishing the wrong thing.
- **Pausing after every task for approval:** the human becomes the bottleneck.
- **Parallel subagents on dependent tasks:** conflicting edits.

## When NOT to Use

- Small changes that fit easily in one session.
- Tightly coupled tasks that must be designed together — do them in one focused session.
- Independent exploratory work across many areas — use `design-parallel-agent-fan-out`.
