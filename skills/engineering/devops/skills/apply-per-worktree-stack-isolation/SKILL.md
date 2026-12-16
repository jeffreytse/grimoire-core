---
name: apply-per-worktree-stack-isolation
description: Use when several git worktrees, branches, or parallel AI agents need to run the app's Docker Compose stack at the same time and they collide — "port is already allocated", a fixed container_name conflict, two branches migrating the same database volume, or tests in one worktree hitting another worktree's containers.
source: Docker, "Compose — specify a project name" and Compose file reference (container_name, ports, networks) documentation; git-worktree(1) documentation; Adam Wiggins, "The Twelve-Factor App" — III Config, VII Port binding (12factor.net); mostafasudo/worktree-compose worktree-compose (MIT)
tags: [git-worktree, docker-compose, dev-environment, parallel-agents, port-allocation, environment-isolation]
related: [apply-git-worktree-isolation, apply-twelve-factor-app, design-e2e-test-data-isolation, design-parallel-agent-fan-out]
---

# Apply Per-Worktree Stack Isolation

Give every worktree its own Compose project — distinct project name, host ports, networks, and volumes — derived deterministically from the worktree, so parallel branches and agents can run, test, and tear down stacks without touching each other.

## Why This Is Best Practice

**Adopted by:** Docker Compose namespaces containers, networks, and volumes by project name precisely so multiple copies of one stack can coexist; preview-environment and per-PR ephemeral environment setups apply the same idea in CI. Twelve-Factor's config-in-environment and port-binding factors make it possible.
**Impact:** Without isolation, the second worktree fails to start (port in use), or worse, starts against the first worktree's database and runs migrations from a different branch on it. Agents running in parallel then report false test results.
**Why best:** Worktrees isolate files but not runtime resources. Namespacing at the Compose project level fixes all shared resources in one place instead of hand-editing ports per branch.

Sources: Docker Compose documentation; git-worktree(1); 12factor.net

## Steps

### 1. Remove hard-coded global names

Delete `container_name:` from the compose file (it defeats project namespacing — use the service name or a network alias instead). Avoid fixed subnets and external named volumes unless they are deliberately shared.

### 2. Parameterize host ports

Write ports as `"${WEB_PORT:-3000}:3000"` so each worktree supplies its own. Container-side ports stay fixed; only host bindings vary.

### 3. Derive a stable identity per worktree

Project name from repo + worktree index or branch slug (`myapp-wt-2-feature-auth`), set via `COMPOSE_PROJECT_NAME` or `-p`. Allocate host ports as base + index × stride, falling back to the next free port, and persist the assignment so it doesn't change between restarts.

### 4. Generate untracked env per worktree

Write the project name and port variables to an untracked env file (`.env.local` or similar) in each worktree. Copy required untracked inputs (secrets files, local config) from the main checkout; never commit generated env files.

### 5. Decide what is shared deliberately

Expensive, read-mostly services (a large seeded search index) can be shared from the main stack; anything written by migrations or tests (databases, queues) must be per-worktree. Seed per-worktree volumes from a snapshot rather than sharing.

### 6. Address services through the tooling, never by global name

Scripts should use `docker compose -p <project> exec web ...` or a wrapper, not `docker exec web`, which may hit another worktree's container. Read ports from the generated env, never assume the defaults.

### 7. Wait for health, then hand over

Start with health checks and `--wait` so agents and test runners only begin when the stack is ready; on failure, surface the failing services' logs.

### 8. Tear down per worktree

`docker compose -p <project> down -v` when a worktree is finished; prune stacks whose worktree no longer exists. Ask before any command that removes volumes across all worktrees.

## Rules

- No `container_name`, fixed subnets, or hard-coded host ports in shared compose files.
- One Compose project name per worktree, stable across restarts.
- Writable state is never shared between worktrees.
- Read assigned ports; don't assume them.
- Generated env files stay untracked.
- Bulk teardown that deletes volumes needs explicit confirmation.

## Examples

**Parallel agents:** Three agents each work in a worktree. Ports are allocated as 20000 + default + index × 100, so worktree 2's web is on 23200 and its Postgres on 25632; each agent runs its own migrations and tests without conflict.

**Fixing a collision:** `container_name: db` blocked the second stack. Removing it and referencing the service by name (`db` on the project network) let both stacks start.

**Shared heavy service:** A 40 GB Elasticsearch index is read-only during feature work; it runs once in the main stack and worktrees connect to it, while each worktree has its own Postgres.

## Common Mistakes

- Isolating files with worktrees but leaving every runtime resource shared.
- Hand-picking ports per branch and committing them.
- Sharing one database volume, so branch migrations corrupt each other.
- Using `docker exec <name>` from a worktree and hitting the wrong stack.
- Leaving dozens of orphaned stacks and volumes after worktrees are deleted.

## When NOT to Use

- Only one checkout ever runs the stack at a time.
- Services with no host-bound resources (pure unit-test runs).
- Fully remote ephemeral environments per branch already provide isolation.
