---
name: write-agent-instructions
description: Use when writing or editing instructions that AI coding agents load — AGENTS.md, CLAUDE.md, Cursor rules, Copilot instructions, or agent skills — and the file has grown long, vague, or contradictory, so agents ignore parts of it, rush steps, or can't tell when a step is done.
source: AGENTS.md open format (agents.md, stewarded by the Agentic AI Foundation); obra/superpowers (writing-skills), MIT; Anthropic, Claude Code memory and best-practices documentation and Agent Skills documentation (2025); OpenAI Codex AGENTS.md guidance; Matt Pocock skills (writing-for-agents) and pstack (no-prose), MIT
tags: [agents-md, claude-md, agent-instructions, ai-coding-agents, progressive-disclosure, skill-authoring]
related: [design-agent-context, design-prompt, write-agent-handoff, apply-convention-codification, write-best-practice-skill]
---

# Write Agent Instructions

Write agent instruction files that are short, specific and layered: always-loaded rules only for what every task needs, details behind pointers loaded on demand, steps with clear completion criteria, and enforceable rules moved into code, lints and tests.

## Why This Is Best Practice

**Adopted by:** AGENTS.md is an open format supported by major coding agents (OpenAI Codex, Cursor, Google Jules, GitHub Copilot and others) and used in tens of thousands of open-source repositories; Anthropic documents CLAUDE.md memory files and Agent Skills with progressive disclosure. Agent-workflow collections (Matt Pocock's writing-for-agents, pstack's no-prose) codify how to write these files.
**Impact:** Always-loaded instructions consume context on every turn, and long or contradictory files reduce how reliably agents follow them; Anthropic's guidance recommends keeping memory files concise and using progressive disclosure so detailed material loads only when relevant. Rules enforced by code (lints, tests, hooks) apply every time, while prose rules are followed only some of the time.
**Why best:** The alternative — one ever-growing instruction file — spends context on irrelevant material, hides the important rules, and invites agents to skip steps. Layered, precise instructions with completion criteria produce more consistent agent behavior.

Sources: agents.md; Anthropic docs, "Manage Claude's memory" and "Agent Skills" (2025); OpenAI, Codex AGENTS.md documentation; mattpocock/skills `writing-for-agents`; backnotprop/pstack `no-prose`

## Steps

### 1. Decide what must be always-on

Keep in the always-loaded file only what nearly every task needs: build/test/lint commands, project layout, key conventions, hard boundaries (what never to do). Target a short file — tens of lines, not hundreds.

### 2. Push details down the ladder

| Tier | Contents | Loaded |
|------|----------|--------|
| Always-on file | Commands, conventions, boundaries | Every session |
| In-file reference | Lookup tables, rule lists | When reading that file |
| Disclosed reference | Detailed guides, specs, skills | Only when a pointer fires |

Write each pointer with its trigger first: "Before changing database schemas, read `docs/migrations.md`."

### 3. Write steps with completion criteria

Each step says what to do and how to tell it's done ("all modified models accounted for in the migration list"), not vague goals ("understand the code"). Demanding criteria drive thorough work; vague ones invite premature completion.

### 4. Be specific and consistent

Use concrete commands, paths and examples. One instruction per point; no synonyms for the same rule; remove contradictions and outdated content.

### 5. Encode enforceable rules in structure

If a rule can be checked mechanically (formatting, forbidden imports, naming, required tests), enforce it with a lint, type, test or hook whose error message names the fix (`apply-convention-codification`), then delete the prose.

### 6. Test and prune

Test instructions the way you test code: first run a realistic scenario without the new instruction and record how the agent fails (baseline), then add the instruction and confirm the behavior changes, then try pressure scenarios that tempt the agent to skip it and close the loopholes you find. Remove lines that don't change behavior. Review the file when the project changes.

## Rules

- Always-on files stay short and cover only universal needs.
- Details live behind trigger-first pointers.
- Every step has a clear completion criterion.
- Use concrete commands, paths and examples.
- Enforce checkable rules with code, then delete the prose.
- Prune lines that don't change agent behavior.

## Examples

**Before:** a 600-line CLAUDE.md mixing history, style opinions, every API's details and duplicated rules. **After:** a 45-line AGENTS.md (commands, layout, 6 conventions, 4 hard boundaries), pointers like "Before adding an endpoint, read `docs/api-guide.md`," formatting and import rules moved into ESLint with fix-naming messages, and a completion check: "Done = `pnpm test` and `pnpm lint` pass and the changelog entry exists."

## Common Mistakes

- **Everything always-on:** context wasted every turn.
- **Vague steps:** "make sure it's good."
- **Contradictions:** old and new rules coexist.
- **Prose for checkable rules:** followed inconsistently.
- **Never pruned:** the file grows with every incident.

## When NOT to Use

- Writing a one-off prompt for a single task — use `design-prompt`.
- Authoring grimoire-core skills — use `write-best-practice-skill`.
- Deciding what context to load per task — use `design-agent-context`.
