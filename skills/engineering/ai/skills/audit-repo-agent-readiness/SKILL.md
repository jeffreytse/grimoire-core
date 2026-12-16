---
name: audit-repo-agent-readiness
description: Use when a team wants AI coding agents to work autonomously in a repository and needs to know whether an agent can set it up, find where a change belongs, verify its work, and deliver a PR without a human unblocking it — or when agents in a repo keep stalling on setup, flaky checks, undocumented commands, or tests that never catch their mistakes.
source: AGENTS.md open format (agents.md); Anthropic, "Claude Code — Best practices for agentic coding" (2025); OpenAI Codex AGENTS.md documentation; Google, "Software Engineering at Google" (O'Reilly, 2020) — hermetic tests and CI; exadel-inc/agentic-readiness-assessment agentic-readiness-assessment (Apache-2.0)
tags: [ai-coding-agents, developer-experience, repository-audit, golden-path, ci-enforcement, agent-guardrails]
related: [write-agent-instructions, design-agent-context, prevent-destructive-agent-commands, audit-ai-agent-ci-workflows, configure-pre-commit-hooks]
---

# Audit Repo Agent Readiness

Assess, with executed evidence rather than documentation alone, whether an agent can go from a clean checkout to a verified change and a PR, then produce a prioritized fix list for the gaps that block it.

## Why This Is Best Practice

**Adopted by:** The AGENTS.md convention and vendor guidance from Anthropic and OpenAI all converge on the same requirements: documented setup, fast targeted checks, a reliable test command, and explicit guardrails. These mirror long-standing developer-experience practices (hermetic builds, CI parity) that matter even more when the contributor cannot ask a colleague.
**Impact:** An agent that cannot reproduce the environment or trust the tests either stalls or ships unverified changes. A test suite that does not fail on an injected defect gives agents false confidence at scale.
**Why best:** Executing the golden path and injecting a probe defect separate what is actually enforced from what is merely written down — the distinction that decides whether autonomous work is safe.

Sources: agents.md; Anthropic Claude Code best practices; *Software Engineering at Google* (2020)

## Steps

### 1. Record the baseline

Commit, branch, dirty files, platform, and tool versions. The audit must leave the tree exactly as found (except its report).

### 2. Classify the repo and name each verification surface

Application, library, infrastructure, docs, data pipeline, monorepo. For each component name the concrete command for: deliverable (build/package/render), primary verification (unit/contract/policy tests), static checks. If a role has no command, say so — no executable verification means not ready.

### 3. Reconstruct the golden path

`setup → targeted feedback → full validation → review/PR`. Read AGENTS.md/CLAUDE.md, README, contribution docs, manifests, task runners, CI config. Trace one representative feature from entry point to persistence and its tests: could a newcomer find where a similar change and its test belong?

### 4. Execute, don't just read

Run setup, build, lint, and tests in a disposable environment. Record what passed, what failed, and what could not run and why (repo gap vs environment limitation).

### 5. Check enforcement and parity

Look for masked exit codes (`|| true`), local checks CI doesn't run, CI jobs that install a tool but test nothing, unpinned setup, stale paths, tests needing undocumented services or credentials, and slow or flaky feedback. Distinguish an enforced control from a documented intention.

### 6. Run a probe defect

Introduce one small reversible bug inside the primary verification scope (flip a boundary, drop a required field). The checks must catch it and point at the file and line. If nothing fails, that is a top-priority finding. Revert and confirm the tree matches the baseline.

### 7. Score agent guardrails by capability

Prevention (deny writes to secrets, protected paths, approval before outward-facing actions) outranks observation (logs, hooks after the fact), which outranks prose. Flag any committed permission bypass or allow-all policy.

### 8. Check context economy

Duplicated or contradictory instruction files, stale instructions that contradict code, giant files on the traced change path, undocumented generated files.

### 9. Report

Verdict, scorecard per area (setup, build, static checks, unit, integration, runtime/UI validation, CI parity, safety/isolation, delivery workflow, guardrails, context), probe result, and fix records with priority, owner, and evidence. Note what is already good and what can be delegated to agents today.

## Rules

- Evidence is an executed command or a currently required CI job; docs alone earn partial credit at most.
- Environment blockers lower confidence; they don't count as passes.
- A probe defect nothing catches is always a top finding.
- Prose rules are not guardrails.
- Leave the tree as you found it.

## Examples

**Masked failure:** `make test` ran `pytest || true`; CI was green on failing tests. Fix record: remove the mask, make CI required.

**Probe miss:** Changing `>=` to `>` in the discount rule broke nothing — no test covered the boundary. Fix record: add boundary tests before delegating pricing work to agents.

**Setup gap:** Tests require a local Redis that no doc mentions; added to the compose file and AGENTS.md, setup now runs in one command.

## Common Mistakes

- Scoring from the README without running anything.
- Counting a configured-but-unused CI tool as enforcement.
- Leaving probe edits in the tree.
- Producing a score with no prioritized, owned fixes.
- Treating a huge AGENTS.md as good guidance; contradictions and bloat cost context.

## When NOT to Use

- Writing or refining the agent instruction file itself — use an agent-instructions skill.
- Repos where no autonomous agent work is planned.
- Security audits of the application code; this audits workflow readiness, not product security.
