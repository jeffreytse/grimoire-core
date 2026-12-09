---
name: configure-pre-commit-hooks
description: Use when formatting errors, lint failures, type errors, secrets, or broken tests keep reaching code review or CI — and the repository needs fast automatic checks that run on each commit (by humans or AI agents) before the code leaves the developer's machine.
source: pre-commit framework documentation (pre-commit.com); Husky and lint-staged documentation; Git documentation, "Customizing Git — Git Hooks"; Matt Pocock skills (setup-pre-commit), MIT
tags: [pre-commit-hooks, git-hooks, linting, code-formatting, secret-scanning, shift-left]
related: [design-ci-pipeline, apply-convention-codification, propose-conventional-commit, prevent-destructive-agent-commands, design-cicd-pipeline-security]
---

# Configure Pre-commit Hooks

Run fast, automatic checks — formatting, linting, type checks, secret scanning, quick tests — on staged files at each commit, and back them up with the same checks in CI.

## Why This Is Best Practice

**Adopted by:** The pre-commit framework is widely used across Python and polyglot projects, and Husky with lint-staged is standard in JavaScript/TypeScript repositories; secret scanners such as gitleaks and detect-secrets are routinely run as hooks. Shifting checks left to the developer's machine is a core DevOps practice, and agent-workflow guides (Matt Pocock's setup-pre-commit) recommend hooks so AI agents get immediate feedback.
**Impact:** Checks at commit time catch formatting, lint and secret problems in seconds, before they consume review attention or CI minutes; secrets caught before commit never enter history, avoiding costly credential rotation and history rewriting. Running only on staged files keeps hooks fast enough that developers don't bypass them.
**Why best:** The alternative — relying on reviewers and CI alone — finds trivial problems late, wastes review time on style, and lets secrets reach remote history. Pre-commit hooks give instant, consistent feedback; CI remains the enforcement backstop.

Sources: pre-commit.com documentation; Husky (typicode.github.io/husky) and lint-staged documentation; Pro Git, "Git Hooks"; mattpocock/skills `setup-pre-commit`

## Steps

### 1. Choose the tool for the ecosystem

- Polyglot or Python: the `pre-commit` framework (`.pre-commit-config.yaml`).
- JavaScript/TypeScript: Husky + lint-staged (`package.json` config).
Install hooks automatically on setup (e.g., `prepare` script or documented `pre-commit install`).

### 2. Pick fast checks for commit time

| Check | Examples |
|-------|----------|
| Formatting (auto-fix) | Prettier, Black, gofmt, rustfmt |
| Linting | ESLint, Ruff, golangci-lint |
| Secret scanning | gitleaks, detect-secrets |
| Basic hygiene | trailing whitespace, large files, merge-conflict markers |
| Type check / quick tests | `tsc --noEmit`, affected unit tests — if fast |

Keep the total under a few seconds for typical commits; move slow suites to pre-push or CI.

### 3. Run on staged files only

Use lint-staged or pre-commit's file filtering so checks touch only changed files. Auto-fixers should re-stage fixed files.

### 4. Mirror checks in CI

Run the same checks in CI (`design-ci-pipeline`) so skipped or missing local hooks can't let problems through. CI is the source of truth.

### 5. Pin versions and share config

Commit the config and pin tool versions so everyone (and every agent) runs identical checks.

### 6. Handle bypasses deliberately

Allow `--no-verify` only for emergencies; CI still catches the issue. Watch for hooks being skipped often — usually a sign they're too slow.

## Rules

- Keep commit-time hooks fast; move slow checks to pre-push or CI.
- Run on staged files only.
- Scan for secrets before commit.
- Mirror every hook in CI.
- Pin tool versions in committed config.
- Treat frequent bypasses as a performance bug in the hooks.

## Examples

**TypeScript monorepo:** Husky installs on `pnpm install`; lint-staged runs Prettier (auto-fix) and ESLint on staged `.ts` files, gitleaks on all staged files, and `tsc --noEmit` on the affected package. Typical commit check: 3 seconds. CI runs the same plus the full test suite. A leaked API key in a test fixture is blocked at commit time.

## Common Mistakes

- **Slow hooks:** full test suites on every commit; developers bypass them.
- **Hooks without CI:** unchecked commits from machines without hooks.
- **Unpinned tools:** different results on different machines.
- **Whole-repo checks:** linting every file on every commit.
- **No secret scanning:** credentials in history.

## When NOT to Use

- Checks that require network services or long runtimes — run them in CI.
- Enforcing branch policies (reviews, approvals) — use repository protection rules.
- Blocking dangerous commands by AI agents — use `prevent-destructive-agent-commands`.
