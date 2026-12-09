---
name: design-agent-context
description: Use when an AI coding agent's output quality drops during a long session, it forgets project conventions, reads the same large files repeatedly, or gets lost on multi-step tasks — and you need to decide what goes into its context, what stays out, and when to hand bulk work to subagents or a fresh session.
source: Anthropic, "Effective context engineering for AI agents" (2025) and Claude Code best practices; Liu et al., "Lost in the Middle — How Language Models Use Long Contexts," TACL (2024); Addy Osmani agent-skills (context-engineering) and pstack (principle-guard-the-context-window), MIT
tags: [context-engineering, ai-agents, context-window, subagents, coding-agents, prompt-design]
related: [write-agent-instructions, write-agent-handoff, design-agentic-workflow, design-prompt, apply-llm-resource-limits, plan-vertical-slice-tasks]
---

# Design Agent Context

Treat the agent's context window as a scarce budget: load only what the current task needs, keep durable rules in short always-loaded files, push bulk reading to subagents or tools, and start fresh sessions at task boundaries.

## Why This Is Best Practice

**Adopted by:** Anthropic's guidance on context engineering and Claude Code best practices, OpenAI's Codex AGENTS.md guidance, and Cursor's rules system all describe curating what goes into an agent's context. Agent-workflow collections (Addy Osmani's agent-skills, pstack) codify it as a core discipline.
**Impact:** Liu et al. (2024) found that language models use information at the start and end of long contexts better than information in the middle, and performance degrades as relevant information is buried — so stuffing context hurts accuracy. Anthropic describes context as a finite resource with diminishing returns, where more tokens can reduce the model's focus.
**Why best:** The alternatives — pasting everything "just in case," or one endless session — bury the important information and let stale or irrelevant material steer the agent. Curated, layered context keeps the agent focused and makes its behavior more predictable.

Sources: Anthropic Engineering, "Effective context engineering for AI agents" (2025); Anthropic, Claude Code best practices; Liu et al., Transactions of the ACL 12 (2024); addyosmani/agent-skills `context-engineering`; backnotprop/pstack `principle-guard-the-context-window`

## Steps

### 1. Layer the context

| Layer | Holds | Loaded |
|-------|-------|--------|
| Always-on rules | Project conventions, commands, boundaries (AGENTS.md / CLAUDE.md) — short | Every session |
| On-demand references | Detailed docs, skills, specs | When the task needs them |
| Task context | The current task, relevant files, acceptance criteria | Per task |
| Working output | Tool results, logs | Transient — summarize, don't accumulate |

Keep always-on files short (`write-agent-instructions`).

### 2. Give the task what it needs, precisely

State the goal, acceptance criteria, relevant file paths and constraints. Point to files instead of pasting them; include examples of the expected pattern.

### 3. Keep bulk out of the main thread

Route large searches, long logs, multi-file surveys and fan-out exploration to subagents or tools that return summaries. Keep conclusions, not raw payloads, in the main context.

### 4. Reset at task boundaries

Start a fresh session (or clear context) when switching tasks or when quality degrades; carry over a concise handoff (`write-agent-handoff`) rather than the whole history.

### 5. Put critical information where it's used

Place key instructions near the start of the prompt or task, repeat critical constraints close to the action, and remove stale or contradictory material.

### 6. Watch for symptoms and adjust

Signs of context trouble: ignoring conventions, repeating work, contradicting earlier decisions, re-reading the same files. Respond by trimming, summarizing, or restarting.

## Rules

- Context is a budget; every token must earn its place.
- Keep always-loaded instructions short and stable.
- Reference files by path; load details on demand.
- Send bulk reading to subagents or tools; keep summaries.
- Start fresh sessions at task boundaries.
- Remove stale or contradictory context.

## Examples

**Agent refactoring a large codebase:** AGENTS.md lists build/test commands and three conventions (40 lines). For each task, the prompt gives the goal, acceptance test, and paths of the 4 relevant files. A subagent surveys 120 call sites and returns a 20-line summary. After each completed task, the session ends with a handoff note and the next task starts fresh.

## Common Mistakes

- **Context stuffing:** whole directories pasted into every prompt.
- **Bloated rules files:** 1,000-line instructions the agent half-follows.
- **Endless sessions:** quality decays as history accumulates.
- **Raw tool output in the main thread:** logs crowd out the task.
- **No acceptance criteria:** the agent can't tell when it's done.

## When NOT to Use

- One-shot, single-file questions — just ask.
- Designing retrieval systems for end users — use `design-rag-system`.
- Writing the always-on instruction file itself — use `write-agent-instructions`.
