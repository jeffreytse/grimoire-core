---
name: apply-shared-state-separation
description: Use when several concurrent actors — threads, processes, services, CI jobs, or parallel AI agents — might write to the same file, branch, database row, cache key, or in-memory object, and the plan is to add locks or retries before asking whether the sharing can be removed.
source: Brian Goetz et al., "Java Concurrency in Practice" (2006); Martin Kleppmann, "Designing Data-Intensive Applications" (2017); Joe Armstrong, Erlang share-nothing process model; pstack (principle-separate-before-serializing-shared-state), MIT
tags: [concurrency, shared-state, race-conditions, partitioning, parallel-agents, locking]
related: [apply-shared-nothing-architecture, apply-idempotent-operations, apply-lightweight-formal-methods, design-agentic-workflow, design-event-driven-architecture]
---

# Apply Shared State Separation

When concurrent actors might write the same thing, first eliminate the sharing — give each its own partition, copy or owner — and serialize through a single writer only when one shared state is truly required.

## Why This Is Best Practice

**Adopted by:** "Java Concurrency in Practice" teaches that the safest shared mutable state is none — confinement and immutability before synchronization; Erlang's share-nothing processes and the actor model, partitioned databases and single-writer designs (Kleppmann) are standard in concurrent and distributed systems. Parallel AI-agent workflows apply the same rule with separate git worktrees or branches per agent (pstack principle).
**Impact:** Goetz et al. show that every piece of shared mutable state requires correct synchronization everywhere it's accessed, and that missing it causes race conditions that are intermittent and hard to reproduce; locks add contention and deadlock risk. Removing sharing eliminates whole classes of bugs instead of guarding against them.
**Why best:** The alternative — adding locks, retries and merge logic around shared state — is complex, slows throughput, and fails subtly. Separation makes concurrency safe by construction; serialization becomes a deliberate, narrow exception.

Sources: Goetz et al., "Java Concurrency in Practice" (2006), ch. 2–3; Kleppmann, "Designing Data-Intensive Applications" (2017), ch. 5–7; Armstrong, "Making reliable distributed systems in the presence of software errors" (PhD thesis, 2003); backnotprop/pstack `principle-separate-before-serializing-shared-state`

## Steps

### 1. List the shared writes

Identify every place two or more actors can write the same resource: files, branches, rows, keys, queues, global variables, build directories.

### 2. Try to eliminate sharing

| Technique | Example |
|-----------|---------|
| Partition | Each worker owns a key range, shard or tenant |
| Confine | Each thread or agent works on its own copy (worktree, temp directory, branch) |
| Make immutable | Write new versions instead of updating in place |
| Separate outputs | Each job writes its own file; merge once at the end |

### 3. If one shared state is required, use a single writer

Route all writes through one owner: a single process, an actor, a queue consumer, or the database with transactions and constraints. Other actors send requests instead of writing directly.

### 4. Make the remaining coordination explicit

Use atomic operations, transactions, optimistic concurrency (version checks) or locks — at the narrowest scope — and make writes idempotent (`apply-idempotent-operations`) so retries are safe.

### 5. Verify under concurrency

Test with concurrent load and randomized interleavings; for critical protocols, model-check (`apply-lightweight-formal-methods`).

## Rules

- Ask "can we remove the sharing?" before adding locks.
- Prefer partitioning, confinement and immutability.
- When sharing is required, have exactly one writer.
- Keep coordination narrow and explicit.
- Make writes idempotent.
- Test under real concurrency.

## Examples

**Five AI agents fixing different tickets in one repository:** Instead of sharing one working directory (agents overwriting each other's files and fighting over `git` state), each agent gets its own git worktree and branch; results merge through PRs, with the CI pipeline as the single integrator. Conflicts drop to the few cases where tickets truly touch the same code.

## Common Mistakes

- **Locks first:** complexity and contention where partitioning would remove the problem.
- **Hidden shared state:** globals, shared temp files, shared build outputs.
- **Multiple writers with "last write wins":** silent data loss.
- **Coarse locks:** throughput collapses.
- **Non-idempotent retries:** duplicate effects after failures.

## When NOT to Use

- Single-threaded code with no concurrent actors.
- Read-only shared data — sharing immutable data is safe.
- Full system architecture decisions about statelessness — see `apply-shared-nothing-architecture`.
