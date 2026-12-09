---
name: write-agent-handoff
description: Use when work must continue in another session — a fresh AI agent context, a different agent, a teammate, or yourself tomorrow — and the conversation is too long to pass along, so the next worker needs a compact record of the goal, current state, decisions made, and the exact next step.
source: Anthropic, "Effective context engineering for AI agents" (2025) — compaction and structured note-taking; Joint Commission / WHO patient-handoff guidance (SBAR, I-PASS) — Starmer et al., NEJM (2014); Matt Pocock skills (handoff) and pstack (show-me-your-work, ketchup), MIT
tags: [agent-handoff, context-compaction, session-continuity, decision-log, ai-agents, knowledge-transfer]
related: [design-agent-context, write-agent-instructions, write-adr, design-agentic-workflow, write-pull-request-description]
---

# Write Agent Handoff

Compress a working session into a short handoff document — goal, state, decisions with reasons, open questions, and the next concrete step — so the next agent or person continues without re-deriving context.

## Why This Is Best Practice

**Adopted by:** Anthropic's context-engineering guidance recommends compaction and structured notes so long-running agents can continue across context resets; Claude Code and other coding agents provide handoff/compact features. Structured handoffs are standard in high-stakes fields: hospitals use SBAR and I-PASS for shift changes, and aviation and operations teams use shift-handover logs. Agent-workflow collections (Matt Pocock's handoff, pstack's decision trail) codify the practice for AI agents.
**Impact:** In the I-PASS study (Starmer et al., NEJM 2014), implementing a structured handoff program across nine hospitals was associated with a 23% reduction in medical errors and a 30% reduction in preventable adverse events — evidence that structure, not length, makes handoffs work. For agents, a compact handoff replaces a long, degraded context with focused, accurate state.
**Why best:** The alternatives — passing the whole transcript or relying on memory — overload the next worker or lose decisions and their reasons, leading to repeated work and reversed decisions. A structured handoff transfers exactly what's needed.

Sources: Anthropic Engineering, "Effective context engineering for AI agents" (2025); Starmer et al., "Changes in Medical Errors after Implementation of a Handoff Program," NEJM 371 (2014); mattpocock/skills `handoff`; backnotprop/pstack `show-me-your-work`

## Steps

### 1. State the goal and done criteria

One or two lines: what the work is for and how the next worker will know it's finished.

### 2. Describe the current state

What's done, what's in progress, what's untouched. Point to files, branches, commits, PRs and tickets by path or link — don't paste their contents.

### 3. Record decisions with reasons

List key decisions and why they were made, including options rejected. This prevents the next worker from undoing deliberate choices.

### 4. List what was tried and failed

Approaches that didn't work and why — so they aren't retried.

### 5. Note open questions and risks

Unresolved questions, assumptions not yet verified, known risks, and anything waiting on a human decision.

### 6. Give the exact next step

One concrete action: "Run `npm test -- payments` and fix the two failing retry tests in `webhook.test.ts`." Include commands to verify state.

### 7. Keep it short and save it where it's found

Aim for under a page. Save it in a predictable place (the PR, the ticket, a `HANDOFF.md` or notes folder) and reference it when starting the next session.

## Rules

- Lead with the goal and done criteria.
- Reference artifacts by path or link; don't paste them.
- Record decisions with their reasons and rejected options.
- Include failed approaches.
- End with one concrete next step and how to verify state.
- Keep it to about a page.

## Examples

**Handoff after a refactoring session:**
- Goal: replace the custom date helper with `Intl.DateTimeFormat`; done when helper deleted and tests pass.
- State: 180/214 call sites migrated (branch `refactor/dates`, commit `a1b2c3`); remaining listed in `notes/remaining-dates.txt`.
- Decisions: kept UTC rendering for invoices (legal requirement, see ADR-014); rejected date-fns (bundle size).
- Failed: automated codemod for relative dates — wrong for future dates.
- Open: does the mobile app depend on the old helper's output format? Unverified.
- Next: migrate the 34 remaining sites, starting with `reports/`; run `pnpm test reports`.

## Common Mistakes

- **Transcript dump:** the next agent drowns in history.
- **No reasons:** decisions get reversed.
- **Vague next step:** "continue the refactor."
- **Missing failures:** dead ends retried.
- **Unstated assumptions:** the next worker builds on something unverified.

## When NOT to Use

- Recording significant architectural decisions permanently — use `write-adr`.
- Describing a finished change for reviewers — use `write-pull-request-description`.
- Short tasks finished within one session.
