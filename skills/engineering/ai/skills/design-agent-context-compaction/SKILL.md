---
name: design-agent-context-compaction
description: Use when a long-running agent session must be summarized to stay inside its context window — auto-compaction is dropping file paths, error messages, or decisions; the agent re-reads files and re-asks settled questions after compaction; or you are choosing when compaction triggers and whether the harness or the model decides.
source: Anthropic, "Effective context engineering for AI agents" (2025) — compaction and tool-result clearing; Yichao Ji (Manus), "Context Engineering for AI Agents — Lessons from Building Manus" (2025); Factory.ai, "Evaluating Context Compression for AI Agents" (2025); Charles Packer et al., "MemGPT — Towards LLMs as Operating Systems" (2023); muratcankoylan/Agent-Skills-for-Context-Engineering context-compression, context-optimization, compaction-control-profiling, self-managed-context (MIT)
tags: [context-compaction, summarization, ai-agents, long-running-sessions, observation-masking, token-efficiency]
related: [design-agent-context, write-agent-handoff, diagnose-agent-context-degradation, design-agent-filesystem-context, profile-agent-token-usage]
---

# Design Agent Context Compaction

Compact a long agent session into a structured, incrementally merged summary that keeps the artifact trail, decisions, and next steps, masks stale tool output first, and is tested with probe questions — so the agent keeps going after compaction instead of re-discovering what it already knew.

## Why This Is Best Practice

**Adopted by:** Claude Code, Codex, and other coding agents auto-compact near the context limit; Anthropic recommends compaction plus clearing old tool results as the first lever for long-horizon tasks; Manus and MemGPT treat the context as managed memory with external storage behind it.
**Impact:** A summary that loses file paths and error strings is cheaper per request but costlier per task — the agent must re-read files and re-run commands to recover. Factory's evaluation found structured summaries kept more task-critical detail (especially which files were touched) than generic or opaque compression.
**Why best:** Truncation loses early constraints; free-form "summarize the conversation" drops identifiers and hallucinates. Structured, anchored summaries with an explicit artifact index make loss visible and keep the session resumable.

Sources: Anthropic (2025); Ji/Manus (2025); Factory.ai (2025); Packer et al. (2023)

## Steps

### 1. Optimize tokens per task, not per request

Measure total tokens from task start to completion, plus re-fetch rate (files re-read, commands re-run after compaction). A smaller summary that triggers re-exploration is a regression.

### 2. Mask before you summarize

Replace old, already-used tool outputs with short references (`[test log, 4k lines, saved to logs/run3.txt — 2 failures in auth_test.py]`). Never mask the latest turn's output or errors still being debugged. Masking is cheap and often removes most of the bulk.

### 3. Define mandatory summary sections

Give the summarizer a fixed template so omissions are visible:

- **Goal and constraints** (verbatim user requirements — protect early turns)
- **Artifact trail:** files created / modified (with what changed) / read; commands run
- **Decisions and rationale**
- **Current state:** what works, what fails, exact error messages and IDs
- **Open questions and next steps**

Add domain sections as needed (root cause for debugging, source/target schema for migrations).

### 4. Merge incrementally, don't regenerate

On each trigger, summarize only newly evicted turns and merge into existing sections, deduplicating by file path and decision. Regenerating from a previous summary compounds loss every cycle. Track the artifact trail in harness state (a file list maintained by tool hooks) rather than trusting the summarizer to remember it.

### 5. Choose the trigger

| Trigger | Use when |
|---------|----------|
| Task/phase boundary | Work has clear phases (research → plan → implement) |
| Fill threshold (well before the limit) | Unpredictable sessions; leave headroom so the summarizer itself isn't under pressure |
| Sliding window + summary | Steady coding sessions; predictable size |

If you let the model decide when to compact, measure it per model: some models compact too early and wipe working state, some never do. Keep a harness-enforced hard limit either way.

### 6. Never compress what must stay exact

Tool definitions, schemas, code being edited, and verbatim requirements stay uncompressed. Code does not paraphrase safely.

### 7. Test with probes

After compaction, ask: "What was the original error?", "Which files have we modified?", "What did we decide about X?", "What's next?" Wrong or vague answers mean the template or merge is losing information. Check probes cover identifiers (function names, paths), not only themes.

## Rules

- Mask stale tool output first; summarize second.
- Summaries follow a fixed sectioned template.
- Merge new content into the existing summary; don't re-summarize summaries.
- Keep the artifact trail in harness state, not only in prose.
- Protect the original goal and user constraints verbatim.
- Validate with probes and re-fetch rate, not ROUGE or summary length.

## Examples

**Debugging session:** After 170 messages, generic compaction produced "we fixed some auth configuration issues"; the agent then re-read six files. A sectioned summary kept "401 on POST /api/auth/login; root cause stale Redis connection in session store; fixed pool in `session/redis.ts`; 2 tests still failing in `login.spec.ts`" and the agent continued directly.

**Masking first:** An agent's context was mostly old `grep` and test output. Replacing outputs older than three turns with saved-file references removed most of the bulk; full summarization was needed far less often.

## Common Mistakes

- **Free-form summaries** that drop paths, error codes, and decisions.
- **Re-summarizing the summary** every cycle until nothing specific remains.
- **Compacting at the last moment,** when the summarizer itself is degraded.
- **Masking error output** the agent is still debugging.
- **Judging compaction by compression ratio** instead of task completion.

## When NOT to Use

- The work is ending and someone else will continue it — write a handoff (`write-agent-handoff`).
- Short sessions that fit the window comfortably.
- Choosing what goes into context in the first place — use `design-agent-context`.
