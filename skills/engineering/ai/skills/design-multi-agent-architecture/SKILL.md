---
name: design-multi-agent-architecture
description: Use when deciding whether an LLM system needs multiple agents at all, or which coordination pattern to use — supervisor/orchestrator, peer handoff (swarm), or hierarchical — because a single agent's context is overflowing, subtasks look parallel or specialized, a framework demo suggests "a team of agents", or an existing multi-agent system costs far more tokens than expected and loses information between agents.
source: Anthropic, "Building effective agents" (2024); Anthropic, "How we built our multi-agent research system" (2025); Walden Yan (Cognition), "Don't Build Multi-Agents" (2025); LangChain, "Benchmarking Multi-Agent Architectures" (2025); Mert Cemri et al., "Why Do Multi-Agent LLM Systems Fail?" (2025); OpenAI Agents SDK handoffs documentation; muratcankoylan/Agent-Skills-for-Context-Engineering multi-agent-patterns (MIT); NeoLabHQ/context-engineering-kit multi-agent-patterns (GPL-3.0)
tags: [multi-agent-systems, agent-architecture, orchestrator-worker, ai-agents, context-isolation, architecture-decision]
related: [design-parallel-agent-fan-out, design-subagent-output-contracts, design-agentic-workflow, apply-subagent-driven-development, design-agent-filesystem-context, audit-llm-task-fit]
---

# Design a Multi-Agent Architecture

Start from one agent, add agents only for context isolation, true parallelism, or a measured specialization gain, then pick the coordination pattern by how tasks decompose and who must see what — and budget for the token multiplier and the information lost at every handoff.

## Why This Is Best Practice

**Adopted by:** Anthropic advises starting with the simplest solution and adding agentic complexity only when it demonstrably helps; its multi-agent research system uses an orchestrator-worker design for breadth-first research. Cognition argues for single-threaded agents on tightly coupled work like coding because parallel agents make conflicting implicit decisions. OpenAI's Agents SDK and LangGraph implement both manager and handoff patterns, and LangChain's benchmarks compare them.
**Impact:** Anthropic reports multi-agent systems use roughly 15× the tokens of a chat interaction (agents alone about 4×), and that the gain comes on broad, parallelizable research — not on tightly coupled tasks. Cemri et al.'s failure taxonomy finds most multi-agent failures stem from specification and inter-agent misalignment, not model capability.
**Why best:** Multiple agents buy context isolation and parallel breadth at the price of tokens, coordination overhead, and lossy handoffs. Making the choice explicitly — with a single-agent baseline — avoids paying that price for an org-chart metaphor.

Sources: Anthropic (2024, 2025); Yan/Cognition (2025); LangChain (2025); Cemri et al. (2025)

## Steps

### 1. Establish the single-agent baseline

Build or estimate the task with one agent plus tools and good context management. Record quality, cost, and latency. If it meets the bar, stop.

### 2. Name the reason to split

Valid reasons:
- **Context isolation:** subtasks each need large, unrelated context that would degrade one window.
- **Parallel breadth:** many independent sources or candidates explored at once.
- **Specialization:** a narrower prompt/tool set measurably improves a subtask.

Invalid: mimicking human roles ("PM agent, architect agent, QA agent") without one of the above.

### 3. Check coupling

If subtasks make interdependent decisions (code in the same module, one consistent narrative), keep one decision-maker. Parallel agents with implicit, conflicting choices are the most common multi-agent failure. Read-only exploration parallelizes well; writes to shared artifacts don't.

### 4. Pick the pattern

| Pattern | Fits | Watch for |
|---------|------|-----------|
| Supervisor / orchestrator-worker | Clear decomposition, need for oversight, synthesis at the end | Supervisor context bloat; paraphrasing worker results ("telephone game") |
| Peer handoff (swarm) | Conversation routes between specialists; the active agent can answer the user directly | Divergence without a state keeper; handoff loops |
| Hierarchical | Very large work with strategy / plan / execute layers | Layer misalignment; overhead |

### 5. Design the handoffs

Decide per subtask what the worker receives (instructions only, or full context) and returns (structured output contract, file artifact). Let workers write results to files or forward them directly rather than having the supervisor restate them.

### 6. Budget and bound

Estimate token cost against the baseline; cap agent count (start with 2–4), turns, and wall time. Add validation between stages so one agent's hallucination doesn't become the next agent's fact.

### 7. Compare against the baseline

Run both on the same eval set. Keep the multi-agent design only if it wins on the metric that matters by enough to justify its cost.

## Rules

- Single agent first; multi-agent must beat it on a measured eval.
- Split for isolation, parallelism, or measured specialization — never for role-play.
- One writer per shared artifact; parallelize reading, not conflicting writes.
- Workers return structured outputs or files, not prose for the supervisor to paraphrase.
- Cap agents, turns, and tokens; validate between stages.

## Examples

**Research product:** A literature-survey agent ran out of context after ~15 sources. An orchestrator spawning 4 workers, each covering one subtopic and writing a sourced report file, covered 60 sources; cost rose several-fold, accepted because survey breadth was the product.

**Coding:** A team built "frontend agent + backend agent + test agent" for a feature. The agents disagreed on the API shape. Returning to one coding agent, with subagents only for read-only codebase search, fixed integration bugs and cut cost.

## Common Mistakes

- **Anthropomorphic team design** without a context or parallelism reason.
- **No single-agent baseline** to compare against.
- **Parallel writers** making conflicting implicit decisions.
- **Supervisor paraphrasing** worker results and losing detail.
- **Unbudgeted token multiplier** discovered in production.
- **Majority vote among agents** treated as verification — agents share biases.

## When NOT to Use

- You've already decided to fan out independent attempts or coverage slices — use `design-parallel-agent-fan-out`.
- Executing a written implementation plan with per-task subagents — use `apply-subagent-driven-development`.
- Deciding whether to use an LLM at all — use `audit-llm-task-fit`.
