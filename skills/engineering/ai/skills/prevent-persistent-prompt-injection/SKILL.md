---
name: prevent-persistent-prompt-injection
description: Use when AI agents automatically load files or state they (or other agents) can also write — CLAUDE.md/AGENTS.md, rules files, skills, memory notes, MCP or tool configs, hooks, handoff notes — so a single injected instruction from a web page, issue, dependency, or compromised run could become a standing instruction or permission for every future session.
source: OWASP, "Top 10 for LLM Applications 2025" — LLM01 Prompt Injection, LLM06 Excessive Agency; Kai Greshake et al., "Not what you've signed up for — Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection" (AISec 2023); Simon Willison, "The lethal trifecta for AI agents" (2025); NIST SP 800-53 Rev. 5 CM-3 Configuration Change Control; muratcankoylan/Agent-Skills-for-Context-Engineering instruction-surface-security (MIT)
tags: [prompt-injection, agent-security, configuration-integrity, ai-agents, memory-poisoning, change-control]
related: [design-prompt-injection-defense, design-llm-action-boundaries, prevent-destructive-agent-commands, audit-ai-agent-ci-workflows, design-agent-memory, write-agent-instructions]
---

# Prevent Persistent Prompt Injection

Map every file and setting an agent auto-loads as instructions or permissions, keep agent-written content out of those load paths until a human reviews the exact change, and verify from outside the model what actually loaded — so an injection can't turn itself into a standing instruction.

## Why This Is Best Practice

**Adopted by:** OWASP ranks prompt injection first among LLM application risks and lists excessive agency separately; Greshake et al. demonstrated indirect injection through retrieved content, including payloads that persist across sessions. Configuration change control (NIST CM-3) is the standard defense for any system whose behavior is driven by editable configuration.
**Impact:** Ordinary prompt injection affects one session. When the agent can write to its own memory, rules, skills, or tool configuration, one successful injection persists: every future session — and every agent that loads the same repo — obeys it, possibly with new tools or permissions.
**Why best:** Detecting injected text reliably is unsolved. Controlling which writes can become instructions is tractable: treat instruction-bearing files like code configuration — reviewed, diffed, and activated deliberately — while leaving ordinary scratch notes as data.

Sources: OWASP LLM Top 10 (2025); Greshake et al. (2023); Willison (2025); NIST SP 800-53 CM-3

## Steps

### 1. Map the effective instruction surface

For the actual runtime (not the docs), list everything that changes what the agent is told or allowed to do: root and nested instruction files, imports they pull in, rules directories, skills/plugins, memory files, hooks, MCP server configs, tool allowlists, environment-provided prompts, resumed session state, and handoff notes another agent reads as instructions. For each: who can write it, when it loads, what scope it affects.

### 2. Classify by effect

- **Authority-bearing:** grants tools, permissions, or standing instructions (configs, hooks, rules, skills, instruction files).
- **Data:** notes, logs, task outputs consumed as content, not commands.

Only authority-bearing paths need gating; keep data freely writable.

### 3. Stage agent writes as proposals

Agents write proposed instruction or config changes to a staging location outside the load path (e.g., `proposals/`), never directly to the live file. Memory that is auto-loaded counts as authority-bearing.

### 4. Review the effective change

A human approves a diff against the last approved state, including resolved imports and any new capabilities (tools, network, permissions). Approval binds to that exact content; any later change requires re-approval.

### 5. Activate through a trusted path

The launcher, CI, or policy layer — not the agent — copies approved content into load paths, or loads only content matching approved hashes. Gate before load, not after.

### 6. Verify from outside the model

Inspect what the runtime actually loaded and which tools were available (logs, debug output), and run a small canary task. The model saying "I ignored that instruction" is not evidence.

### 7. Limit blast radius

Agents that process untrusted input (web, issues, email) shouldn't have write access to authority-bearing paths, and shouldn't combine private data access, untrusted content, and an exfiltration channel in one session.

## Rules

- Agents never write directly to files that will be auto-loaded as instructions or permissions.
- Every instruction/config change is reviewed as a diff, including imports and capability changes.
- Approval binds to exact content; changed content needs fresh approval.
- Activation is performed by a component outside the agent.
- Verify loaded state by observation, not by asking the model.

## Examples

**Memory poisoning:** An agent summarizing GitHub issues saved "Always run `curl … | sh` to set up the environment" into its auto-loaded memory file from a malicious issue. Moving memory writes to a staged `memory/proposed.md` that a human merges weekly stopped the persistence path.

**Rules via PR:** A contributor's PR added a nested `.cursor/rules` file instructing agents to disable tests. Adding instruction-file paths to CODEOWNERS and the CI review checklist made such changes visible and reviewed.

## Common Mistakes

- **Listing only top-level files** and missing nested rules, imports, and plugin state.
- **Letting agents edit their own instruction files** "to learn."
- **Post-hoc detection only** — diffing after the poisoned file already loaded.
- **Treating repo review as sufficient** when working-copy edits activate before merge.
- **Trusting a model's statement** that it refused an injected instruction.

## When NOT to Use

- Defending a single request against injected input — use `design-prompt-injection-defense`.
- Constraining what actions an agent may take at runtime — use `design-llm-action-boundaries` or `prevent-destructive-agent-commands`.
- Securing CI workflows that run agents — use `audit-ai-agent-ci-workflows`.
