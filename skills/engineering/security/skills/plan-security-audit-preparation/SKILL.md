---
name: plan-security-audit-preparation
description: Use when an external security audit or penetration test of a codebase is scheduled — typically one to two weeks out — and the team wants auditors to spend their limited hours on deep, high-value issues rather than on build problems, missing docs, dead code, or bugs a linter would have found.
source: Trail of Bits, "How to prepare for a security audit" (blog.trailofbits.com, 2018) and Building Secure Contracts audit-prep checklist; OpenZeppelin, "Preparing for a security audit" readiness guidance; OWASP Software Assurance Maturity Model (SAMM) v2 — Security Testing; trailofbits/skills audit-prep-assistant (CC-BY-SA-4.0)
tags: [security-audit, audit-readiness, code-freeze, documentation, static-analysis, scoping]
related: [design-threat-model, write-static-analysis-rule, audit-test-coverage, audit-security-code-maturity, design-secure-sdlc]
---

# Plan Security Audit Preparation

Before auditors arrive, set explicit review goals, clear out the easy findings yourself, freeze a reproducible version with a clear scope, and write the documentation auditors would otherwise spend days reconstructing.

## Why This Is Best Practice

**Adopted by:** Trail of Bits, OpenZeppelin, and other audit firms publish preparation checklists and ask clients to complete them before kickoff; OWASP SAMM treats scoping and preparing for security testing as part of a mature program.
**Impact:** Audits are time-boxed. Every hour spent getting the build to work, reporting compiler warnings, or reverse-engineering intended behavior is an hour not spent on design flaws and subtle logic bugs — the findings only experts can provide.
**Why best:** Preparation shifts commodity work to the team, which knows the code best, and gives auditors goals and documentation that make "is this behavior intended?" answerable.

Sources: Trail of Bits, "How to prepare for a security audit" (2018); Building Secure Contracts; OpenZeppelin audit readiness guidance; OWASP SAMM v2; trailofbits/skills audit-prep-assistant

## Steps

### 1. Set review goals

Write down the security level targeted, the areas of greatest concern, the worst-case outcomes for the project, and specific questions you want answered ("can a liquidator be front-run?").

### 2. Resolve the easy issues

- Run static analyzers and linters; fix or document every finding as an accepted risk.
- Raise test coverage on critical paths; make the full suite pass.
- Remove dead code, unused dependencies, and stale features.

### 3. Make the code accessible

- List in-scope and out-of-scope files; explain directory layout and dependencies.
- Write build and test instructions and verify them on a fresh machine or container.
- Freeze a commit hash and tag; lock dependency versions.
- Mark copied, forked, or vendored code and highlight your modifications so auditors focus on your changes.

### 4. Write the documentation auditors need

- Architecture diagrams and sequence diagrams of the main flows.
- Actors, roles, privileges, and trust assumptions.
- Invariants that must always hold, and known risks or accepted limitations.
- Glossary of domain terms; external integrations (oracles, bridges, third-party APIs) and assumptions about them.

### 5. Prepare logistics

Name a point of contact, set a response time for auditor questions, share prior audit reports and known issues, and agree on the finding-reporting channel.

### 6. Hold the freeze

Avoid changing the audited commit during the audit; if changes are unavoidable, track them for a differential review.

## Rules

- The audit commit is frozen and reproducible.
- Scope is written down, including what is excluded.
- Known issues and accepted risks are disclosed up front.
- Tool-detectable issues are resolved before the audit.
- Invariants and trust assumptions are documented.

## Examples

**Before prep:** Auditors spend day one fixing a broken build script and day two asking what the `keeper` role is allowed to do. Static analysis findings make up a third of the report.

**After prep:** A tagged commit with a Docker-based build, a scope table, role and invariant documentation, and a clean analyzer run. Auditors start on the liquidation logic on day one; the report contains design-level findings.

## Common Mistakes

- **Moving target** — pushing changes to the audited branch mid-audit.
- **No goals** — auditors guess at what matters most.
- **Hiding known issues** — auditors rediscover them at your expense.
- **Docs written after the audit** instead of before.

## When NOT to Use

- Internal continuous review — use `design-secure-sdlc`.
- Assessing overall engineering maturity — use `audit-security-code-maturity`.
- Choosing whether to audit at all — that is a risk and budget decision.
