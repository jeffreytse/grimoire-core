---
name: prevent-destructive-agent-commands
description: Use when AI coding agents can run shell commands in a repository or environment — and a mistaken or over-eager action like force-pushing, `git reset --hard`, deleting branches, `rm -rf`, dropping databases, or deploying to production could destroy work or data before a human notices.
source: OWASP Top 10 for LLM Applications (2025) — LLM06 Excessive Agency; Anthropic, Claude Code permissions and hooks documentation; NIST SP 800-53 AC-6 (least privilege); Matt Pocock skills (git-guardrails-claude-code) and pstack (principle-never-block-on-the-human), MIT
tags: [ai-agent-safety, guardrails, destructive-commands, least-privilege, claude-code-hooks, excessive-agency]
related: [design-agentic-workflow, configure-pre-commit-hooks, design-prompt-injection-defense, apply-change-impact-analysis, design-branching-strategy]
---

# Prevent Destructive Agent Commands

Let agents act freely on reversible work, but block or require human confirmation for irreversible commands — through permission rules and hooks enforced by the tool, not by instructions the agent might ignore.

## Why This Is Best Practice

**Adopted by:** OWASP's Top 10 for LLM Applications lists Excessive Agency (LLM06) as a top risk and recommends limiting agent permissions and requiring human approval for high-impact actions. Agent tools build this in: Claude Code permission modes, allow/deny rules and PreToolUse hooks; Cursor and Codex sandboxing and approval settings. Least privilege (NIST SP 800-53 AC-6) is a foundational security control.
**Impact:** Agents follow prose instructions imperfectly and can be misled by prompt injection, so a single mistaken command — a force-push or hard reset — can erase hours of work or data. Tool-enforced blocks apply every time regardless of what the model decides, while allowing reversible actions keeps agents productive instead of interrupting the human constantly.
**Why best:** The alternatives — full autonomy, or asking permission for everything — either risk irreversible damage or make agents useless. Classifying actions by reversibility and enforcing the line in the tool gives speed on safe work and safety on dangerous work.

Sources: OWASP, "Top 10 for LLM Applications 2025," LLM06 Excessive Agency; Anthropic, Claude Code documentation — "Identity and Access Management/permissions" and "Hooks"; NIST SP 800-53 Rev. 5, AC-6; mattpocock/skills `git-guardrails-claude-code`; backnotprop/pstack `principle-never-block-on-the-human`

## Steps

### 1. Classify actions by reversibility

| Class | Examples | Policy |
|-------|----------|--------|
| Reversible | Editing files, running tests, local commits, creating branches | Allow without asking |
| Hard to reverse | `git push`, merging, installing dependencies, schema migrations in dev | Confirm or allow per project |
| Irreversible / external | `git push --force`, `git reset --hard`, `git clean -fd`, `git branch -D`, `rm -rf`, dropping databases, production deploys, sending messages or payments | Block or require explicit human approval |

### 2. Enforce in the tool, not the prompt

Configure deny/ask rules in the agent's permission settings, and add a pre-execution hook that inspects commands and blocks dangerous patterns with a message explaining the safe alternative. Instructions in AGENTS.md are a supplement, not the control.

### 3. Apply least privilege to credentials

Give agents credentials scoped to what they need: no production database or cloud admin credentials in development sessions; read-only tokens where possible; separate deploy permissions.

### 4. Add server-side protection

Protect important branches (no force-push, required reviews) on the git host, keep backups, and enable soft-delete where available — defense in depth if local guardrails are bypassed.

### 5. Sandbox risky work

Run agents in containers, worktrees or disposable environments when they need broad command access.

### 6. Test and maintain the guardrails

Try the blocked commands to confirm they're stopped; review logs of blocked attempts; update patterns as tools change.

## Rules

- Reversible work proceeds without blocking the human.
- Irreversible or external actions require human approval or are blocked.
- Enforce with permissions and hooks, not prose.
- Scope agent credentials to least privilege.
- Back up local guardrails with server-side protections.
- Verify guardrails by testing them.

## Examples

**Claude Code in a team repository:** Settings deny `git push --force*`, `git reset --hard*`, `git clean*`, `git branch -D*` and `rm -rf*`, and require confirmation for `git push`. A PreToolUse hook blocks `DROP TABLE` against non-local databases. The agent works with a development database user; `main` is branch-protected on GitHub. The agent edits, tests and commits locally without interruptions; a mistaken `git reset --hard` is blocked with a message suggesting `git stash`.

## Common Mistakes

- **Prose-only rules:** "never force-push" in CLAUDE.md, unenforced.
- **Asking about everything:** humans rubber-stamp approvals.
- **Production credentials in dev sessions.**
- **No server-side protection:** one bypass destroys history.
- **Never testing the guardrail:** patterns that don't match real commands.

## When NOT to Use

- Fully sandboxed throwaway environments with no valuable data — guardrails can be lighter.
- Code-quality checks on commit — use `configure-pre-commit-hooks`.
- Defending against malicious inputs to the agent — also apply `design-prompt-injection-defense`.
