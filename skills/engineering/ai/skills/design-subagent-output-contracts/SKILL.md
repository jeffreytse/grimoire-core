---
name: design-subagent-output-contracts
description: Use when an AI agent delegates work to subagents — code search, edits, reviews, research — and their results come back as long prose that floods the main context, varies in shape every time, and can't be parsed or checked reliably by the orchestrating agent.
source: Anthropic, Claude Code subagents documentation and "How we built our multi-agent research system" (2025); OpenAI and Anthropic structured outputs / JSON schema tool-use documentation; caveman agent skills (cavecrew investigator, builder, reviewer — JuliusBrussee/caveman), MIT
tags: [subagents, output-contracts, structured-output, ai-orchestration, context-efficiency, agent-roles]
related: [design-agent-context, design-parallel-agent-fan-out, apply-subagent-driven-development, apply-concise-agent-output, write-code-review-comments]
---

# Design Subagent Output Contracts

Give each subagent a narrow role and a fixed, terse output format — including explicit status values for failure cases — so the orchestrator receives small, predictable, checkable results instead of free-form prose.

## Why This Is Best Practice

**Adopted by:** Anthropic's multi-agent research system has subagents return condensed findings to a lead agent, and Claude Code subagents return summaries to the main thread; model providers offer structured outputs (JSON schemas, tool-call arguments) so programs can rely on response shape. The caveman collection's cavecrew defines three role agents — investigator, builder, reviewer — each with a strict compressed output contract.
**Impact:** Subagent results are inserted into the orchestrator's context verbatim, so a verbose 2,000-token report costs that much main-context budget every time; fixed terse formats keep orchestration context small and make results machine-checkable (e.g., greppable `path:line` lists). Explicit failure statuses prevent subagents from silently doing something different when a task is too big or ambiguous.
**Why best:** The alternatives — free-form subagent reports, or one general-purpose subagent for everything — produce inconsistent, bloated results the orchestrator must re-read and re-interpret. Narrow roles with contracts make delegation cheap and reliable.

Sources: Anthropic Engineering, "How we built our multi-agent research system" (2025); Anthropic, Claude Code documentation "Subagents"; Anthropic and OpenAI structured-output documentation; JuliusBrussee/caveman `cavecrew`

## Steps

### 1. Define narrow roles

| Role | Does | Doesn't |
|------|------|---------|
| Investigator | Locates code, usages, facts (read-only) | Suggest fixes or edit |
| Builder | Makes a bounded edit to known files | Explore or expand scope |
| Reviewer | Audits a diff and reports findings | Rewrite the code |

Add roles only when tasks differ meaningfully.

### 2. Specify the output format exactly

- Investigator: `path:line — symbol — short note`, then `totals: <counts>`, or `No match.`
- Builder: `path:line-range — change summary`, then `verified: <re-read OK | mismatch @ path:line>`.
- Reviewer: one line per finding — `path:line: severity: problem. fix.` (`write-code-review-comments`).
Use JSON schemas when a program consumes the output.

### 3. Define terminal statuses for non-success

Give explicit tokens the orchestrator can branch on: `too-big`, `needs-confirm`, `ambiguous`, `regressed`, `no-match`. Subagents stop and report instead of improvising.

### 4. Brief with what the role needs

Pass paths, the specific question or edit, and constraints — not the whole conversation (`design-agent-context`). Builders should receive known file locations from an investigator, not search themselves.

### 5. Chain roles

Typical chains: investigator → builder → reviewer (locate, fix, verify); parallel investigators for broad scouting (`design-parallel-agent-fan-out`); builder alone when the site is known.

### 6. Validate outputs

Check results against the contract (parse the format, verify paths exist, re-read edited lines). Reject or retry malformed outputs.

## Rules

- One narrow role per subagent type.
- Fixed, terse output format per role.
- Explicit status tokens for failure and ambiguity.
- Brief with paths and constraints, not history.
- Validate every output against its contract.
- Keep raw detail in the subagent; return conclusions.

## Examples

**Renaming a function across a repo:** Investigator returns 23 lines of `path:line — fetchUser — call site` plus `totals: 23 sites, 9 files` (about 300 tokens instead of a 2,500-token narrative). Builder edits the 9 files and returns `verified: re-read OK`. Reviewer returns two findings, one `risk:` about a dynamic string call it found. A builder asked to change 40 files returns `too-big.` and the orchestrator splits the task.

## Common Mistakes

- **Free-form reports:** context bloat and inconsistent shapes.
- **General-purpose subagents for everything:** scope creep.
- **No failure statuses:** subagents improvise when stuck.
- **Builders that search:** duplicated exploration and token waste.
- **Unvalidated outputs:** hallucinated paths accepted.

## When NOT to Use

- Single-agent tasks small enough to do directly.
- Exploratory research where open-ended prose is the desired output.
- Overall workflow design — use `apply-subagent-driven-development` or `design-parallel-agent-fan-out`.
