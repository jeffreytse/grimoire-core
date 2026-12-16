---
name: design-hosted-agent-sandbox
description: Use when building infrastructure where AI coding or background agents run remotely without a developer watching — per-task cloud sandboxes, agents triggered from Slack, issues, or CI, many sessions in parallel — and you must decide isolation, startup speed, credentials and commit identity, network access, how results leave the sandbox, and cost and time limits.
source: Alexandru Agache et al., "Firecracker — Lightweight Virtualization for Serverless Applications" (NSDI 2020); Google, gVisor documentation; OWASP, "Top 10 for LLM Applications 2025" — LLM06 Excessive Agency; GitHub Docs, "About Copilot coding agent" (2025) — ephemeral Actions-based environment and firewall; OpenAI, "Introducing Codex" (2025) — per-task cloud sandboxes; NIST SP 800-190, "Application Container Security Guide" (2017); muratcankoylan/Agent-Skills-for-Context-Engineering hosted-agents (MIT)
tags: [agent-sandbox, background-agents, isolation, ai-agents, cloud-infrastructure, least-privilege, cost-control]
related: [design-durable-agent-execution, prevent-destructive-agent-commands, design-llm-action-boundaries, apply-llm-resource-limits, apply-git-worktree-isolation]
---

# Design a Hosted Agent Sandbox

Give every remote agent session its own disposable, strongly isolated environment, prebuilt so it starts fast, with scoped short-lived credentials, restricted network egress, explicit output channels (branch, PR, artifacts), and hard limits on time and spend — so unattended agents can do real work without touching anything they shouldn't.

## Why This Is Best Practice

**Adopted by:** Hosted coding agents converge on this shape: GitHub's Copilot coding agent runs in an ephemeral GitHub Actions environment with a network firewall and pushes to its own branch; OpenAI's Codex runs each task in its own cloud sandbox. Multi-tenant platforms isolate untrusted code with microVMs (Firecracker, used by AWS Lambda) or user-space kernels (gVisor). OWASP lists excessive agency as a top LLM risk.
**Impact:** An agent with a developer's long-lived token and open network on a shared machine can leak secrets, push to protected branches, or affect other sessions after a single prompt injection or bad command. Slow sandbox startup makes background agents feel broken and pushes teams back to running them on laptops with broader access.
**Why best:** Per-session disposable isolation bounds the damage of any mistake to one throwaway environment; scoped credentials and explicit output channels make every change reviewable; prebuilt images make the safe path also the fast one.

Sources: Agache et al. (2020); gVisor docs; OWASP LLM Top 10 (2025); GitHub Docs (2025); OpenAI (2025); NIST SP 800-190

## Steps

### 1. Choose the isolation boundary

Plain containers share the host kernel — acceptable for trusted internal code only. For agent-executed, potentially injected code, use microVMs or a sandboxed runtime (gVisor, Kata, Firecracker). One session per sandbox; never reuse a sandbox across users.

### 2. Prebuild images for fast start

Bake repository checkout, dependencies, and build caches into images rebuilt on a schedule; keep a small warm pool for popular repos. At session start, fetch only the latest commits. Let the agent start reading while sync finishes, but block writes until the tree is current.

### 3. Scope credentials

Issue short-lived, repo-scoped tokens per session (e.g., a GitHub App installation token) rather than personal long-lived tokens. Refresh before expiry for long tasks. Decide commit identity: the app as committer, the requesting user as co-author, so changes are attributable. Never mount production secrets.

### 4. Restrict network egress

Default-deny outbound; allow package registries, the code host, and the model API. Log denied requests. Open more only per task, with approval.

### 5. Define output channels

Work leaves the sandbox only as a branch, PR, uploaded artifacts (logs, screenshots, reports), and a session summary. No direct pushes to protected branches; merge stays a human action.

### 6. Persist session state

Snapshot or checkpoint so follow-up messages resume the same environment; queue follow-ups that arrive mid-run rather than starting a conflicting session.

### 7. Enforce limits and teardown

Per-session wall-clock limit, idle timeout, token and compute budget, max concurrent sessions per user. Destroy the sandbox at the end; keep only the outputs and logs.

### 8. Measure

Time to first agent action, session success rate, PR merge rate, cost per merged PR, and egress denials.

## Rules

- One disposable, strongly isolated sandbox per session.
- Short-lived, least-privilege, repo-scoped credentials; no personal or production secrets.
- Default-deny network egress with an explicit allowlist.
- Changes leave only as reviewable branches, PRs, and artifacts.
- Hard time and cost limits; guaranteed teardown.

## Examples

**Slack-triggered fixes:** An engineer asks a bot to fix a flaky test. A warm sandbox from the hourly image starts in seconds, pulls latest `main`, and the agent pushes `agent/fix-flaky-login-test` and opens a draft PR attributed to the app with the engineer as co-author. Egress logs show one blocked call to an unknown telemetry host, flagged for review.

**Cost runaway prevented:** A session looped on a failing build for hours before limits existed. A 60-minute cap and token budget now end such sessions with a summary of what was tried.

## Common Mistakes

- **Shared long-lived sandboxes** that leak state between users.
- **Personal access tokens** with org-wide scope inside the sandbox.
- **Open egress** "because package installs need it."
- **Cold builds on every session** — users abandon slow agents.
- **No timeout or budget** — runaway sessions.

## When NOT to Use

- Agents running locally under a developer's supervision — use `prevent-destructive-agent-commands` and `apply-git-worktree-isolation`.
- Making a long workflow survive restarts — use `design-durable-agent-execution`.
