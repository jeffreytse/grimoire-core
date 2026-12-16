---
name: design-agent-filesystem-context
description: Use when an LLM agent's context fills with large tool outputs, logs, search results, or subagent reports; its plan drifts or is lost after compaction; subagents pass findings through long messages that get paraphrased; or always-loaded instructions keep growing — and the agent has file read/write and search tools it could use as overflow memory.
source: Anthropic, "Effective context engineering for AI agents" (2025) — just-in-time retrieval and structured note-taking; Anthropic, "How we built our multi-agent research system" (2025) — subagent artifacts written to a filesystem; Yichao Ji (Manus), "Context Engineering for AI Agents — Lessons from Building Manus" (2025) — file system as context, todo.md recitation; Anthropic, "Agent Skills" progressive disclosure (2025); muratcankoylan/Agent-Skills-for-Context-Engineering filesystem-context (MIT)
tags: [filesystem-context, scratchpad, ai-agents, context-offloading, just-in-time-retrieval, token-efficiency]
related: [design-agent-context, design-agent-context-compaction, design-subagent-output-contracts, design-agent-memory, write-agent-handoff, apply-shared-state-separation]
---

# Design Agent Filesystem Context

Use files as the agent's overflow layer: write bulky outputs and plans to disk, keep only short references and summaries in the prompt, retrieve slices on demand with search and ranged reads, and give each subagent its own output file — so nothing is lost and nothing irrelevant occupies the window.

## Why This Is Best Practice

**Adopted by:** Anthropic recommends just-in-time retrieval (keep identifiers, load content via tools) and structured note-taking outside the context window; its multi-agent research system has subagents write artifacts to a filesystem instead of routing everything through the lead agent. Manus treats the file system as unlimited, persistent context and keeps a `todo.md` it rewrites to keep goals in recent attention. Agent Skills use progressive disclosure — names in context, full files loaded when relevant.
**Impact:** A single search or log dump can add thousands of tokens that stay in history for the rest of the session. Offloading keeps the full output recoverable while the prompt carries a short pointer; message-passing between agents loses detail at every paraphrase.
**Why best:** Dropping outputs loses information; keeping them degrades attention. Files keep both: full fidelity on disk, minimal footprint in context, and a resumable record if the session compacts or crashes.

Sources: Anthropic (2025, two posts); Ji/Manus (2025); Anthropic Agent Skills docs

## Steps

### 1. Set an offload threshold

Tool outputs above a few thousand tokens go to a file. Return to context: path, size, and a 2–5 line summary of what matters (counts, errors, matches).

### 2. Retrieve slices, not files

Use `grep`/`rg` with context lines, globbed listings, and ranged reads. Check file size before reading; never cat a large file into context.

### 3. Persist the plan and re-read it

Keep the plan, checklist, and progress in a structured file (Markdown checklist or JSON). Re-read it at the start of each step and after any compaction; update it as items complete. This keeps goals in recent attention on long tasks.

### 4. Give subagents file outputs

Each subagent writes to its own path (`work/<agent-id>/findings.md`) following an output contract; it returns only the path and a brief summary. The coordinator reads the files it needs directly. Separate directories prevent write conflicts.

### 5. Load instructions on demand

Keep only names and one-line descriptions of skills/reference docs in the always-on prompt; load the full file when a task needs it.

### 6. Organize for discovery

Predictable layout (`plans/`, `logs/`, `work/<agent>/`, `notes/`), descriptive names with run IDs, a schema for any file appended to repeatedly.

### 7. Clean up

Retention rules for scratch files (per-run directories, deleted or archived at run end). Verify a path still exists before reusing it from an earlier turn.

## Rules

- Large outputs go to files; context gets a pointer and a summary.
- Read with search and line ranges, never whole large files.
- The plan lives in a file and is re-read after compaction.
- One output location per subagent; no shared mutable file without a protocol.
- Use paths relative to the project root.
- Scratch space has a retention policy.

## Examples

**Test triage:** A 9,000-line test log was saved to `logs/test-run-3.txt`; context received "312 passed, 4 failed: auth_test.go (2), cache_test.go (2); first failure line 4410". The agent used `grep -n -A20 FAIL` to read only the failures.

**Research fan-out:** Five subagents each wrote `work/<topic>/report.md` with sources; the lead read the reports directly instead of receiving five paraphrased message summaries, and cited sources accurately.

## Common Mistakes

- **Returning full tool output** "in case it's needed."
- **Plans that live only in chat,** lost at compaction.
- **Several agents appending to one file** without isolation.
- **Unbounded scratch directories** that make listings noisy.
- **Hard-coded absolute paths** that break in other checkouts or containers.

## When NOT to Use

- Single-turn tasks or outputs that fit comfortably in context.
- The agent has no file tools (pure chat API) — use summarization instead (`design-agent-context-compaction`).
- Cross-session knowledge the agent should remember long-term — use `design-agent-memory`.
