---
name: design-agent-memory
description: Use when AI agents repeat the same mistakes across sessions, forget decisions and project facts they learned last week, or rebuild context from scratch every time — and you need a deliberate place and process for what agents should remember, how it's written, and how it stays accurate.
source: Anthropic, "Effective context engineering for AI agents" (2025) — structured note-taking — and Claude Code memory documentation; Charles Packer et al., "MemGPT — Towards LLMs as Operating Systems" (2023); Matt Pocock skills (chief-of-staff) and pstack (recall, reflect), MIT
tags: [agent-memory, ai-agents, knowledge-management, session-continuity, lessons-learned, context-engineering]
related: [design-agent-context, write-agent-instructions, write-agent-handoff, apply-convention-codification, write-adr]
---

# Design Agent Memory

Give agents a small, curated, file-based memory — durable facts, decisions and lessons, each dated and sourced — that they read when relevant, update at the end of work, and prune when it goes stale, with recurring lessons promoted into rules or code.

## Why This Is Best Practice

**Adopted by:** Anthropic recommends structured note-taking outside the context window for long-horizon agent work and ships file-based memory (CLAUDE.md, memory directories, a memory tool); other coding agents (Cursor rules and memories, Codex AGENTS.md) provide similar persistence. Research systems such as MemGPT (Packer et al., 2023) manage memory tiers beyond the context window. Agent-workflow collections use dated wikis and reflection passes (Pocock's chief-of-staff, pstack's recall and reflect).
**Impact:** Packer et al. showed that managing memory outside the context window lets agents handle conversations and documents far beyond their context limits while staying consistent. Persisting lessons stops the same corrections from being given repeatedly; curating them prevents outdated or wrong memories from steering future work.
**Why best:** The alternatives — no memory (repeat every lesson) or dumping whole transcripts into memory (noise, contradictions, stale facts) — both waste effort. Small, curated, sourced memory gives continuity without clutter.

Sources: Anthropic Engineering, "Effective context engineering for AI agents" (2025); Anthropic, "Manage Claude's memory" documentation; Packer et al., "MemGPT: Towards LLMs as Operating Systems," arXiv:2310.08560 (2023); mattpocock/skills `chief-of-staff`; backnotprop/pstack `recall`, `reflect`

## Steps

### 1. Decide what deserves memory

| Remember | Don't remember |
|----------|----------------|
| User and team preferences, corrections given | What the code or git history already records |
| Decisions and their reasons (or pointers to ADRs) | Transient task details |
| Project facts not obvious from the code (constraints, deadlines, external contacts' roles) | Secrets, credentials, personal data |
| Lessons from mistakes | Raw transcripts or tool output |

### 2. Structure it

One fact per entry or file, with a short title, the fact, why it matters, date, and source. Keep an index (one line per entry) that agents load; load full entries only when relevant (`design-agent-context`).

### 3. Write at the end of work

At the end of a task or session, reflect: what did we learn that future sessions need? Update existing entries rather than duplicating; link related entries.

### 4. Read before acting

At session start or task start, consult the index and relevant entries. Treat memories as claims about the past — verify file names, flags or facts before relying on them.

### 5. Promote recurring lessons into structure

When the same lesson appears twice, encode it as a rule in the instruction file (`write-agent-instructions`) or better, as a lint, test or check (`apply-convention-codification`), then simplify the memory.

### 6. Prune and correct

Delete or update memories that are wrong or outdated; date-stamp so age is visible; review periodically.

## Rules

- Store only what isn't derivable from code or history.
- One fact per entry, dated and sourced.
- Keep a short index; load details on demand.
- Verify memories before acting on them.
- Promote repeated lessons into rules or checks.
- Never store secrets or unnecessary personal data.

## Examples

**Team using a coding agent on a payments repo:** `memory/` holds 14 entries: "Invoices must render in UTC (legal) — see ADR-014," "Sandbox webhooks arrive out of order — always sort by sequence," "Release freezes the last week of each quarter." After the agent twice forgot to run the migration check, the lesson became a pre-commit hook and the memory entry was removed.

## Common Mistakes

- **Transcript dumps as memory:** noise drowns signal.
- **Stale memories trusted blindly:** renamed files, removed flags.
- **Duplicates and contradictions:** no update discipline.
- **Lessons never promoted:** the same correction repeated forever.
- **Sensitive data in memory files.**

## When NOT to Use

- Passing state to the very next session for one task — use `write-agent-handoff`.
- Permanent architectural decisions — use `write-adr`, and point to it from memory.
- Retrieval over large document collections for end users — use `design-rag-system`.
