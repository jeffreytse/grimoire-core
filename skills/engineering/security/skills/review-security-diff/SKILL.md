---
name: review-security-diff
description: Use when reviewing a pull request, commit, or diff for security impact — especially changes touching authentication, authorization, cryptography, input validation, external calls, or value transfer — and a general code review would judge it by size or style rather than by what the change could let an attacker do.
source: Google Engineering Practices, "What to look for in a code review" (google.github.io/eng-practices); OWASP Code Review Guide v2 (2017); Microsoft SDL, security code review practice; trailofbits/skills differential-review (CC-BY-SA-4.0); cloudflare/security-audit-skill security-audit DIFF-REVIEW (MIT)
tags: [security-code-review, differential-review, pull-request, blast-radius, regression, git-blame]
related: [review-pull-request, apply-change-impact-analysis, apply-audit-context-building, validate-security-finding, design-threat-model]
---

# Review Security Diff

Classify each changed file by security risk rather than size, recover why removed code existed, measure who calls the changed code, check that tests cover it, and model an attacker against every high-risk change — then write findings down with line and commit references.

## Why This Is Best Practice

**Adopted by:** Microsoft SDL and the OWASP Code Review Guide both require security-focused review of changes touching trust boundaries; Google's review guidelines ask reviewers to consider security on every CL. Security consultancies run "differential review" as a standard engagement type for diffs between audited and new versions.
**Impact:** Small diffs cause large incidents — Heartbleed's root cause was a missing bounds check of a few lines, and Apple's "goto fail" was a single duplicated line. Removed validation and "harmless refactors" are recurring sources of regressions.
**Why best:** Size-based triage ("small PR, quick look") inverts the risk. Risk-first triage spends reviewer attention where an attacker would, and git history reveals whether deleted code was a deliberate security fix.

Sources: OWASP Code Review Guide v2 (2017); Google eng-practices, "What to look for"; Microsoft SDL; Heartbleed (CVE-2014-0160), Apple goto fail (CVE-2014-1266); trailofbits/skills differential-review

## Steps

### 1. Establish the baseline

Identify the base revision and what it already guaranteed. For unfamiliar code, build context first (`apply-audit-context-building`) on the touched components.

### 2. Triage each file by risk, not size

- **High** — auth, access control, crypto, secrets, external calls, value transfer, deserialization, validation removed or loosened
- **Medium** — business logic, state transitions, new public APIs or endpoints
- **Low** — comments, tests, UI copy, logging (unless logging secrets)

Treat a "pure refactor" of high-risk code as high until proven otherwise.

### 3. Scale depth to codebase size

Small codebases: read all dependencies. Medium: one hop of callers and callees, priority files. Large: critical paths only — and state that limitation in the report.

### 4. Interrogate removed and changed code

For every deleted check, guard, or condition, run `git blame`/`git log -S` on the base to learn why it was added. A deleted line that came from a security fix is an immediate escalation.

### 5. Measure blast radius

Count direct and transitive callers of changed functions, and list external consumers (APIs, serialized formats, other services). Rate impact by reach, not by line count.

### 6. Check test coverage of the change

Confirm tests exercise the changed lines, including failure paths. Missing tests on high-risk changes raise the risk rating.

### 7. Model an attacker for each high-risk change

Who is the attacker, what input do they control, what path reaches the change, what do they gain? Write a concrete scenario, not a generic class name.

### 8. Write the report

Per finding: file and line, commit, risk level, attack scenario, evidence, recommendation. State coverage limits and confidence explicitly.

## Rules

- Risk drives depth; diff size does not.
- Blame every removed security-relevant line.
- Blast radius is counted, not guessed.
- Untested high-risk changes are flagged, not excused.
- Every finding is concrete: line, commit, attacker, impact.
- Say what you did not review.

## Examples

**Removed check:** A PR "simplifies" a request handler and drops `if (len > MAX_HDR) return ERR;`. `git log -S MAX_HDR` shows it was added in a 2021 CVE fix. Escalated as High; the author restores it with a regression test.

**Refactor with blast radius:** Renaming and restructuring `verifyToken()` looks cosmetic, but it now returns `null` instead of throwing on expired tokens. 23 callers; four treat any non-throw as success. Finding: authentication bypass on expired tokens.

## Common Mistakes

- **"Small PR, quick review"** — triaging by line count.
- **"I know this code"** — skipping baseline context and history.
- **Ignoring deletions** — reviewing only added lines.
- **Generic findings** — "possible injection" with no path or attacker.
- **Silent coverage gaps** — not stating which files were skimmed or skipped.

## When NOT to Use

- Greenfield code with no baseline — do a full security review instead.
- Documentation-only or formatting-only changes.
- General correctness/style review — use `review-pull-request`.
