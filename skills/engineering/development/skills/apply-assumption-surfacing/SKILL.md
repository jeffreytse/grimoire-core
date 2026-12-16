---
name: apply-assumption-surfacing
description: Use when starting a coding task — especially as an AI coding agent — whose request could be read more than one way, rests on unstated assumptions about data, scope, or behavior, or has a simpler alternative than the one asked for, and guessing silently would produce work that has to be redone.
source: Andrej Karpathy, post on LLM coding pitfalls (X, January 2026); multica-ai/andrej-karpathy-skills "Think Before Coding" (MIT); Karl Wiegers & Joy Beatty, "Software Requirements" (3rd ed., 2013); Barry Boehm, "Software Engineering Economics" (1981) — cost of late requirement fixes
tags: [requirements-clarification, assumptions, ai-coding-agents, ambiguity, tradeoffs, communication]
related: [apply-surgical-code-changes, apply-goal-driven-execution, apply-yagni-principle, design-agentic-workflow, write-agent-instructions]
---

# Apply Assumption Surfacing

Before writing code, state the assumptions you are making, list the plausible interpretations when the request is ambiguous, name simpler alternatives, and ask when something is unclear instead of guessing and running with it.

## Why This Is Best Practice

**Adopted by:** Requirements engineering (Wiegers & Beatty) treats eliciting and confirming assumptions as the first step of any change; Karpathy's widely shared critique of LLM coding agents named silent wrong assumptions as the top failure ("they make wrong assumptions on your behalf and just run along with them without checking"), and the andrej-karpathy-skills guidelines built on it are used as CLAUDE.md and Cursor rules by many teams.
**Impact:** Boehm's data showed requirement errors found late cost far more to fix than ones caught before construction. For agents the cost is concrete: a confident 300-line change built on the wrong interpretation is thrown away, and reviewers lose trust.
**Why best:** The alternatives — picking one interpretation silently, or asking about everything — either waste the whole task or the user's time. Surfacing only the assumptions that change the outcome, with a proposed default, gets alignment in one short exchange.

Sources: Karpathy (2026); multica-ai/andrej-karpathy-skills; Wiegers & Beatty, *Software Requirements* (2013); Boehm, *Software Engineering Economics* (1981)

## Steps

### 1. Restate the task in one sentence

If you can't, the request is unclear — stop and ask.

### 2. List assumptions that change the result

Data shape, which users or callers are affected, performance target, backward compatibility, scope (one file vs. all call sites). Ignore assumptions that don't change what you'd build.

### 3. Enumerate interpretations when ambiguous

"Make search faster" → lower latency per query? Higher throughput? Faster perceived load? Present them with the tradeoff of each; don't pick silently.

### 4. Name a simpler approach if one exists

"A database index may solve this without the caching layer you asked for — want me to try that first?" Push back when the request is more complex than the goal needs.

### 5. Ask, or proceed with a stated default

Ask when a wrong guess is expensive or irreversible. When it's cheap to change, proceed and say which assumption you chose so the user can correct it.

### 6. Flag confusion found mid-task

If the code contradicts the request (the "bug" is intended behavior, the function has three callers you didn't expect), stop and report rather than improvising.

## Rules

- Never silently choose between materially different interpretations.
- Surface only assumptions that change the outcome.
- Offer a recommended default with each question.
- State the assumptions you proceeded on in the final report.
- Stop and ask when you notice an inconsistency, don't paper over it.

## Examples

**"Add export to the users page."** Assumptions surfaced: CSV (not Excel), current filter applied, all columns except password hash, synchronous for under 10k rows. One question: "Should export respect the current filter? I'll default to yes." User corrects the format to XLSX before any code is written.

**Mid-task contradiction:** Asked to fix "duplicate orders," the agent finds duplicates come from an intentional retry path. It reports this with two options (idempotency key vs. dedupe on read) instead of deleting the retry.

## Common Mistakes

- **Guessing and running** — building on an unchecked interpretation.
- **Question floods** — ten questions where one matters.
- **Asking without a default** — forcing the user to design the answer.
- **Hiding confusion** — writing plausible code around something not understood.
- **Never pushing back** on overcomplicated requests.

## When NOT to Use

- Trivial, unambiguous edits (rename a variable, fix a typo).
- Exploratory spikes where the user wants options built quickly — use throwaway prototypes.
- Deciding whether a feature is needed at all — use `apply-yagni-principle`.
