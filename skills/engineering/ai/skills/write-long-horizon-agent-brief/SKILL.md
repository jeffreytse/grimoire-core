---
name: write-long-horizon-agent-brief
description: Use when writing the launch prompt for an AI agent (or orchestrator of many agents) that will work unattended for hours or days on a hard problem — research, a large migration, a proof, a difficult bug — where a vague goal will be met by an answer-shaped near miss, a status report instead of a result, early give-up, or a self-approved "done".
source: OpenAI, "GPT-5 prompting guide" (2025) — agentic persistence and stop conditions; Anthropic, "Claude prompting best practices" (2025) — long-horizon reasoning and state tracking; Anthropic, "How we built our multi-agent research system" (2025) — delegation briefs; C.A.R. Hoare, "An Axiomatic Basis for Computer Programming" (CACM 1969) — pre/postconditions; muratcankoylan/Agent-Skills-for-Context-Engineering long-horizon-prompting (MIT)
tags: [long-horizon-agents, agent-brief, success-criteria, ai-agents, autonomous-agents, task-specification]
related: [write-agent-instructions, design-agentic-workflow, design-subagent-output-contracts, design-autonomous-improvement-loop, write-agent-handoff]
---

# Write a Long-Horizon Agent Brief

Write the success predicate first, define every load-bearing term including degenerate cases, list the near misses that do not count, give the auditor a domain-specific failure checklist, and make "return" conditional on the artifact surviving verification — so a long unattended run can't end with something that only looks done.

## Why This Is Best Practice

**Adopted by:** OpenAI's agentic prompting guidance centers explicit completion criteria and persistence instructions; Anthropic's guidance for long-horizon work stresses clear success criteria, state tracking in files, and verification; Anthropic's research system found under-specified subagent briefs caused duplicated and missed work. The underlying idea is the postcondition from program specification.
**Impact:** A short interactive prompt fails cheaply — you correct it next turn. A multi-hour run with a weak spec fails expensively and late: the agent narrows scope, returns a plan or survey, reports progress instead of results, or quits. Persistence instructions without matching verification increase the chance the agent games its own success check.
**Why best:** A precise, checkable "done" lets both the agent and an independent auditor decide completion without judgment calls, and closes the loopholes an agent under pressure will otherwise find.

Sources: OpenAI (2025); Anthropic (2025, two posts); Hoare (1969)

## Steps

### 1. Write the success predicate first

One sentence stating what must be true of the returned artifact, with scope spelled out ("for every endpoint in `api/v2`, …"). If you can't write it, the task isn't ready for a long run — run a scoping session first.

### 2. List non-counting outcomes

Ask: "What would a capable agent under pressure return instead of a real solution?" Typical answers: narrowed scope, special cases only, a plan or survey, dependence on an unvalidated assumption, small-sample evidence, a mocked or skipped check. List each explicitly as not counting.

### 3. Define load-bearing terms

Define every term the predicate relies on, including degenerate cases (empty input, duplicates, zero, ties) that a lazy solution would exploit.

### 4. Make checks runnable

Turn every mechanically checkable part into a command: tests that must pass, invariants, schema validation, benchmark thresholds. Keep at least one check outside the agent's ability to edit.

### 5. Write the auditor checklist

Enumerate the domain-specific ways a result can look right and be wrong. Verification uses a fresh-context reviewer with this list, not the author's self-critique. State which findings block return (those shown with evidence — failing check, counterexample, reproduction) and which are logged as non-blocking.

### 6. Set orchestration and handoff contracts (if multi-agent)

Each worker: one-line role, required artifacts, named checks, and which downstream stage waits on them. Keep early workers independent; group approaches by underlying idea; mark routes blocked when they stall.

### 7. Set reporting and return rules

Progress reports must reference artifacts and evidence produced in the session, not activity. Return only when the predicate's checks pass and no blocking finding is open — not on confidence or elapsed time.

### 8. Add effort, budget, and contamination guards

An effort floor (don't give up before X) if give-up drift is a risk; hard budgets enforced by the harness; rules for what external search may be used for when independence matters.

### 9. Red-team the brief

Ask a fresh model: "What's the cheapest way to make this look done without solving it?" Patch every gap it names. Judge the brief across several runs, not one.

## Rules

- Success predicate before anything else.
- Every plausible near miss is listed as non-counting.
- Return conditions are predicates over the artifact, never over confidence or effort.
- Pair every persistence instruction with a verification gate.
- Verification uses an independent reviewer with a domain checklist.
- Hard limits live in the harness; prompt-stated limits are advisory.
- Keep it lean — outcome, constraints, done-bar, failure modes; leave the path to the model.

## Examples

**Migration brief:** "Done means: every module under `src/` compiles under TypeScript strict mode, `npm test` passes, and no `any` or `@ts-ignore` was added (checked by `scripts/no-escape.sh`). Does not count: excluding files from `tsconfig`, loosening compiler flags, deleting tests." The agent's first attempt excluded two directories — the brief had already ruled that out, and the check script caught it.

**Research brief:** A literature review brief added "a survey of approaches does not count; return a ranked recommendation with the three deciding experiments cited and quoted." Runs stopped returning generic overviews.

## Common Mistakes

- **Goal without a predicate** ("improve performance").
- **Status-report contracts** ("report progress hourly") instead of artifact contracts.
- **Self-verification** by the agent that built the artifact.
- **Over-prescribed step-by-step scripts** that fight the model's own planning.
- **Persistence without verification** — "don't stop until done" with no check of done.
- **Judging the brief on one run.**

## When NOT to Use

- Short interactive tasks with a human reviewing each turn.
- Standing project instructions (AGENTS.md, CLAUDE.md) — use `write-agent-instructions`.
- Passing in-progress work to another session — use `write-agent-handoff`.
