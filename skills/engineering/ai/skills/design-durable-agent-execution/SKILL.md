---
name: design-durable-agent-execution
description: Use when an AI agent or background job runs long, multi-step work — tool calls, LLM turns, scheduled follow-ups, human approvals — on infrastructure that can evict, restart, or redeploy it mid-task, and work is being lost, repeated, or left half-done after a crash, timeout, or deploy.
source: Temporal documentation — durable execution, workflow determinism, idempotent activities; Azure Durable Functions documentation — orchestrator constraints; Cloudflare Workflows — "Rules of Workflows"; Hector Garcia-Molina and Kenneth Salem, "Sagas" (SIGMOD 1987); cloudflare/skills agents-sdk durable-execution, queue-retries, human-in-the-loop (Apache-2.0)
tags: [durable-execution, ai-agents, checkpointing, idempotency, retries, human-in-the-loop]
related: [design-agentic-workflow, design-agent-memory, apply-idempotent-operations, design-llm-action-boundaries, design-entity-actor-coordination, apply-llm-resource-limits]
---

# Design Durable Agent Execution

Structure long-running agent work as named, checkpointed, idempotent steps with an explicit recovery handler, bounded retries, recorded failures, and approval waits that time out safely — so eviction or redeploy resumes the task instead of losing or duplicating it.

## Why This Is Best Practice

**Adopted by:** Temporal, AWS Step Functions, Azure Durable Functions, and Cloudflare Workflows all implement durable execution: each step's result is persisted, failed steps retry, and completed steps are not re-run. Their documented rules converge — steps must be idempotent, orchestration code must be deterministic, and state must live in step results, not in local variables. Cloudflare's Agents SDK applies the same model to agents with checkpointed "fibers" and a recovery hook.
**Impact:** Agent tasks run for minutes to days and call tools with side effects. Without checkpoints, an eviction restarts from zero (re-sending emails, re-charging cards) or silently drops the task. Retries without idempotency duplicate effects; retries without a budget burn tokens and money.
**Why best:** Making the process itself never fail is impossible on serverless and edge platforms. Persisting progress at step boundaries and designing steps to be safely repeatable gives exactly-once *effects* on top of at-least-once *execution*.

Sources: Temporal docs; Azure Durable Functions docs; Cloudflare "Rules of Workflows"; Garcia-Molina & Salem, "Sagas" (1987); cloudflare/skills agents-sdk

## Steps

### 1. Split the task into named steps at side-effect boundaries

Each LLM call, tool call with external effects, or wait is its own step. Give steps stable names so a resumed run can tell which completed.

### 2. Checkpoint step results, not process memory

Persist each step's output (or a compact checkpoint) to durable storage before moving on. On recovery the closure and local variables are gone — only stored data survives. Checkpoints should replace, not merge, unless the API says otherwise; keep them serialisable and small.

### 3. Write an explicit recovery handler

On restart, read the last checkpoint and decide: resume at the next step, re-run the in-flight step, or compensate. Never assume the in-flight step did or did not happen — check with an idempotency key or the external system.

### 4. Make every side-effecting step idempotent

Pass an idempotency key derived from task id + step name to payment, email, and write APIs. Read-before-write where the target has no idempotency support. Keep non-deterministic choices (timestamps, random ids, LLM output) inside steps so a replay reuses the recorded value.

### 5. Bound retries and record failures

Retry transient errors with exponential backoff and jitter, up to a budget; classify non-retryable errors (validation, auth) and fail fast. Retry delays keep compute alive and cost money — use a scheduled wake-up for long waits. If the queue has no dead-letter store, write failed items to one yourself for audit and replay.

### 6. Schedule future work durably

Use the platform's durable scheduler (alarm, cron, delayed message) for follow-ups, not in-process timers. Choose one-time delay, calendar cron, or fixed interval deliberately; make scheduled callbacks idempotent.

### 7. Gate irreversible actions on approvals that persist and time out

Persist the pending approval, release resources while waiting, and resume on the response. Define the timeout outcome — usually cancel or escalate, never "proceed" — and handle it before the gated action can run.

### 8. Compensate multi-step effects that cannot be atomic

For sequences across systems (reserve → charge → ship), define a compensating action per step (saga) and run them in reverse on failure.

## Rules

- State lives in persisted step results, never only in memory.
- Every side-effecting step takes an idempotency key.
- Non-determinism is captured inside a step and replayed.
- Retries are bounded; non-retryable errors fail fast.
- Failures are recorded somewhere you can replay from.
- Approval timeouts default to not acting.
- Prefer a durable workflow engine over hand-rolled checkpointing for long pipelines.

## Examples

**Research agent survives eviction:** Steps: `plan` → `search[1..n]` → `summarise` → `email-report`. After a deploy evicts it during `search[4]`, the recovery handler reads the checkpoint `{done: [plan, search1-3]}`, re-runs `search[4]`, and continues. `email-report` uses key `task-42:email-report`, so a duplicate replay does not send twice.

**Approval with timeout:** A refund agent persists `pending_approval{amount, expiresAt}` and sleeps. After 24 hours without a response, the timeout handler marks the refund `escalated` and notifies a human; it never issues the refund on timeout.

## Common Mistakes

- **Relying on the closure being restored** after a restart.
- **Calling `Date.now()` or the LLM outside a step**, so replay takes a different branch.
- **Unbounded retries** on a non-retryable 400.
- **Dropping items after the retry budget** with no failure record.
- **Holding compute open** for hours waiting on a human.

## When NOT to Use

- Short, single-request agent turns that finish within one invocation.
- Deciding which actions need approval at all — use `design-llm-action-boundaries`.
- Structuring the plan-validate-execute loop itself — use `design-agentic-workflow`.
