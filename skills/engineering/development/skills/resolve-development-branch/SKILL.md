---
name: resolve-development-branch
description: Use when implementation on a feature branch or worktree is complete — by a developer or an AI agent — and it's time to decide how to integrate it (merge, pull request, keep, or discard), but tests haven't been confirmed green, the base branch is unclear, or old branches and worktrees are left lying around.
source: Git documentation (git-merge, git-worktree, git-branch); GitHub Docs, "About pull requests"; Paul Hammant, trunkbaseddevelopment.com — short-lived branches; obra/superpowers (finishing-a-development-branch), MIT
tags: [git-workflow, branch-integration, pull-requests, worktree-cleanup, ai-coding-agents, merge-strategy]
related: [design-branching-strategy, write-pull-request-description, apply-git-worktree-isolation, apply-evidence-before-completion, prevent-destructive-agent-commands, apply-trunk-based-development]
---

# Resolve Development Branch

Finish a branch deliberately: confirm tests pass, identify the base branch, choose an integration option (merge, pull request, keep, or discard), execute it, and clean up the branch and worktree.

## Why This Is Best Practice

**Adopted by:** Short-lived branches integrated promptly are a core trunk-based development practice used by high-performing teams (DORA research), and pull-request workflows on GitHub and GitLab are standard for integrating changes. obra's Superpowers codifies a finish-the-branch routine for AI agents: verify, choose, execute, clean up.
**Impact:** DORA's State of DevOps research associates short-lived branches and frequent integration with higher delivery performance and fewer merge problems. Explicit cleanup avoids stale branches and worktrees that confuse later work and waste disk space.
**Why best:** The alternatives — leaving finished branches unmerged, merging without a green test run, or deleting work without confirmation — cause integration pain, broken main branches, or lost work. A short, explicit finish routine makes integration safe and tidy.

Sources: Git documentation (git-scm.com/docs); GitHub Docs, "About pull requests"; trunkbaseddevelopment.com; DORA, "Accelerate State of DevOps Report"; obra/superpowers `finishing-a-development-branch`

## Steps

### 1. Verify tests

Run the full test suite (and lint/type checks). If anything fails, stop and fix or report — no integration on a red build (`apply-evidence-before-completion`).

### 2. Identify the context

Which branch is this, what is its base (`main`, a release branch), is it in a worktree, and is the work pushed?

### 3. Choose the integration option

| Option | When |
|--------|------|
| Open a pull request | Team workflow requires review or CI on the host (most common) |
| Merge locally into base | Solo repos or pre-agreed small changes, after review |
| Keep the branch | Work paused or awaiting decisions |
| Discard | Experiment failed or superseded |

For agents, the human chooses; discarding or force-updating shared branches is a one-way door requiring explicit confirmation (`prevent-destructive-agent-commands`).

### 4. Execute

- PR: push the branch, write the description (`write-pull-request-description`), request review.
- Local merge: update the base, merge (or rebase per team policy), re-run tests on the merged result, push.
- Discard: confirm, then delete the branch.

### 5. Clean up

Remove the worktree (`git worktree remove`), prune stale worktrees, and delete merged branches locally and remotely as appropriate (`apply-git-worktree-isolation`).

### 6. Report

State what was done: branch, option chosen, test results observed, links to the PR or merge commit.

## Rules

- No integration without a green test run.
- Know the base branch before merging.
- Discarding work requires explicit confirmation.
- Re-run tests after merging.
- Clean up branches and worktrees after integration.
- Keep branches short-lived.

## Examples

**Agent finishes a feature in a worktree:** Runs `pnpm test` and `pnpm lint` — all green. Base is `main`. The user chooses "open a pull request." The agent pushes `feature/team-invites`, opens a PR with summary, evidence and merge-danger sections, and after the PR merges removes `.worktrees/team-invites` and deletes the local branch.

## Common Mistakes

- **Merging on a red build:** breaking the main branch.
- **Wrong base:** merging into an outdated or wrong branch.
- **Deleting unpushed work without confirmation.**
- **Long-lived branches:** painful merges later.
- **Leftover worktrees and branches:** clutter and confusion.

## When NOT to Use

- Defining the team's overall branching model — use `design-branching-strategy`.
- Writing the PR description — use `write-pull-request-description`.
- Release branching and versioning for shipped products — follow release management practices.
