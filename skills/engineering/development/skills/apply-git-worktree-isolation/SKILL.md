---
name: apply-git-worktree-isolation
description: Use when starting feature work, running an AI agent on a task, or working on several branches at once — and switching branches in one checkout keeps interrupting work, stashing loses changes, or parallel agents and humans overwrite each other's files in the same working directory.
source: Git documentation, "git-worktree" (git-scm.com); Anthropic, Claude Code documentation on running parallel sessions with git worktrees; obra/superpowers (using-git-worktrees), MIT
tags: [git-worktree, workspace-isolation, parallel-development, ai-agents, branching, developer-workflow]
related: [apply-shared-state-separation, design-parallel-agent-fan-out, apply-subagent-driven-development, design-branching-strategy, prevent-destructive-agent-commands]
---

# Apply Git Worktree Isolation

Give each feature, agent or parallel task its own git worktree — a separate working directory on its own branch sharing one repository — so work never collides, and clean worktrees up when done.

## Why This Is Best Practice

**Adopted by:** `git worktree` is a built-in Git feature for multiple working trees; Anthropic's Claude Code documentation recommends worktrees for running parallel sessions, and many agent tools (Claude Code, Cursor, Codex, Conductor-style orchestrators) create worktrees automatically per agent or task. obra's Superpowers makes an isolated worktree the first step before executing any plan.
**Impact:** Separate working directories eliminate the main failure modes of shared checkouts — half-finished changes mixed into another branch, lost stashes, and concurrent agents overwriting files — while sharing one object store keeps disk use and clone time low. Each task's diff stays clean and reviewable.
**Why best:** The alternatives — switching branches with stashes, or multiple full clones — are error-prone or wasteful. Worktrees provide isolation with minimal overhead and work naturally with parallel agents (`apply-shared-state-separation`).

Sources: Git documentation, git-worktree(1); Anthropic, Claude Code documentation "Common workflows — Run parallel Claude Code sessions with Git worktrees"; obra/superpowers `using-git-worktrees`

## Steps

### 1. Check whether you're already isolated

If the session already runs in a linked worktree or the tool created one, use it — don't nest worktrees. (In a linked worktree, `git rev-parse --git-dir` differs from `--git-common-dir`; check you aren't in a submodule.)

### 2. Prefer the tool's native worktree support

If the agent tool provides worktree creation, use it so the tool tracks and cleans up correctly.

### 3. Otherwise, create one with git

Pick a consistent location (a configured directory, an existing `.worktrees/`, or a sibling folder). If it's inside the repository, make sure it's in `.gitignore`. Then:

`git worktree add .worktrees/<task> -b <branch> <base>`

### 4. Set up the worktree

Install dependencies, copy needed local config (never commit secrets), and run the test suite to confirm a clean baseline before starting work.

### 5. Work and integrate

Commit on the worktree's branch; integrate through a PR or merge as usual (`design-branching-strategy`).

### 6. Clean up

When the branch is merged or abandoned, remove the worktree (`git worktree remove <path>`) and prune stale entries (`git worktree prune`); delete the branch if no longer needed.

## Rules

- One worktree per feature, agent or parallel task.
- Don't create a worktree inside an existing worktree.
- Prefer the tool's native worktree management.
- Keep in-repo worktree directories git-ignored.
- Verify a clean test baseline before starting.
- Remove worktrees when work is merged or abandoned.

## Examples

**Three agents on three tickets:** Each agent gets `git worktree add .worktrees/ticket-41 -b ticket-41 main` (and 42, 43). Each installs dependencies and runs tests, works independently, and opens its own PR. After merging, `git worktree remove .worktrees/ticket-41` and `git worktree prune` clean up. No agent ever touched another's files.

## Common Mistakes

- **Shared checkout for parallel agents:** overwritten files and tangled diffs.
- **Worktree directory not ignored:** worktree contents show up as untracked files.
- **Skipping the baseline test run:** pre-existing failures blamed on new work.
- **Forgotten worktrees:** disk clutter and stale branches.
- **Nested worktrees:** confusing state and broken paths.

## When NOT to Use

- Single, short tasks in a clean checkout.
- Repositories where tooling can't handle multiple working copies (some large monorepo setups) — use the repo's supported sandboxing.
- Workflows requiring fully separate clones for security isolation.
