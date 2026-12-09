---
name: design-parallel-agent-fan-out
description: Use when a task with AI agents is broad (many files, sources, or test cases to cover) or uncertain (several plausible solutions) — and a single sequential agent is slow, misses coverage, or commits to its first idea — so you're considering running multiple agents in parallel and combining or choosing among their results.
source: Anthropic, "How we built our multi-agent research system" (2025); Mark Chen et al., "Evaluating Large Language Models Trained on Code" (Codex, 2021) — pass@k; Xuezhi Wang et al., "Self-Consistency Improves Chain of Thought Reasoning" (ICLR 2023); pstack (swarm, arena), MIT
tags: [multi-agent, parallel-agents, best-of-n, fan-out, ai-orchestration, coverage]
related: [design-agentic-workflow, design-agent-context, apply-shared-state-separation, apply-adversarial-design-review, apply-throwaway-prototyping]
---

# Design Parallel Agent Fan-Out

Use parallel agents in two patterns — fan-out (split broad work into independent parts and merge one report) and best-of-N (run several candidates at the same task and select or combine the best) — with isolated workspaces, clear briefs, and an explicit selection step.

## Why This Is Best Practice

**Adopted by:** Anthropic's research feature uses an orchestrator that spawns parallel subagents; coding agents (Claude Code subagents, Codex parallel tasks, Cursor background agents) support running several agents at once; best-of-N sampling with selection is standard in AI evaluation and code generation. Agent-workflow collections codify both patterns (pstack's swarm for fan-out, arena for best-of-N).
**Impact:** Anthropic reported that its multi-agent research system (an orchestrator plus parallel subagents) outperformed a single-agent setup by about 90% on its internal research evaluation, at the cost of substantially more tokens. Chen et al. (2021) showed that sampling more candidate programs sharply raised the chance at least one passes the tests (pass@k), and Wang et al. (2023) showed that sampling multiple reasoning paths and selecting by consistency improves accuracy.
**Why best:** The alternatives — one agent doing broad work sequentially, or accepting a single attempt at an uncertain problem — trade away coverage and quality. Parallelism helps when parts are independent or when diversity of attempts matters; it wastes tokens when tasks are tightly coupled.

Sources: Anthropic Engineering, "How we built our multi-agent research system" (2025); Chen et al., arXiv:2107.03374 (2021); Wang et al., ICLR (2023); backnotprop/pstack `swarm`, `arena`

## Steps

### 1. Check the task fits parallelism

Good fits: independent parts (many directories, sources, test scenarios, or review dimensions), or uncertain solutions with an objective way to compare. Poor fits: tightly coupled changes to the same code, or tasks needing shared evolving state. Weigh token cost against value.

### 2. Choose the pattern

| Pattern | Use when | Output |
|---------|----------|--------|
| Fan-out | Broad work splits into independent parts | Merged report or set of changes |
| Best-of-N | Several approaches are plausible | Selected (or grafted) best candidate |

### 3. Write precise briefs

Each agent gets: objective, scope boundaries (what not to touch), expected output format, tools allowed, and success criteria. Vague briefs cause duplication and gaps.

### 4. Isolate workspaces

Give each agent its own worktree, branch or output file so they don't overwrite each other (`apply-shared-state-separation`).

### 5. Merge or select explicitly

- Fan-out: the orchestrator deduplicates, resolves conflicts and verifies claims before reporting.
- Best-of-N: compare candidates against objective criteria (tests passing, benchmarks, review findings); pick a base and graft strong parts from others where useful. Verify the final result (`apply-adversarial-design-review` for high stakes).

### 6. Bound cost

Cap the number of agents and tokens; start with 2–3 candidates or a handful of workers; scale only when results justify it.

## Rules

- Parallelize only independent parts or genuinely uncertain solutions.
- Every agent gets a precise brief with scope and output format.
- Isolate each agent's workspace.
- Select by objective criteria, not by length or confidence of output.
- Verify merged or selected results.
- Cap agent count and token budget.

## Examples

**Security review of a large monorepo:** Fan-out to six agents, one per service, each briefed to check authentication, input validation and secrets, returning findings as JSON. The orchestrator deduplicates 41 raw findings to 17, verifies each by reading the code, and reports 9 confirmed issues. **Choosing a caching strategy:** best-of-N with three agents implementing write-through, write-behind and TTL caching in separate worktrees; the benchmark suite and failure-injection tests pick write-through, with the TTL candidate's invalidation logic grafted in.

## Common Mistakes

- **Parallelizing coupled work:** agents conflict on the same files.
- **Vague briefs:** duplicated coverage and gaps.
- **Shared workspace:** agents overwrite each other.
- **Selecting by eloquence:** the most confident answer, not the best.
- **Unbounded fan-out:** large token bills for little gain.

## When NOT to Use

- Small or tightly coupled tasks — one agent is faster and cheaper.
- When there's no objective way to compare candidates.
- Designing the overall agent workflow — use `design-agentic-workflow`.
