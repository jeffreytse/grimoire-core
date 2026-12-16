---
name: audit-security-code-maturity
description: Use when assessing how security-mature a smart contract codebase is before an audit, launch, or investment decision — beyond whether specific bugs exist — across arithmetic, logging, access control, complexity, decentralization, documentation, transaction ordering, low-level code, and testing.
source: Trail of Bits, "Building Secure Contracts" — Code Maturity Evaluation framework (secure-contracts.com); Trail of Bits audit reports' code-maturity scorecards; OWASP Software Assurance Maturity Model (SAMM) v2; trailofbits/skills code-maturity-assessor (CC-BY-SA-4.0)
tags: [code-maturity, smart-contracts, security-assessment, scorecard, audit-readiness, maturity-model]
related: [review-smart-contract-security, plan-security-audit-preparation, audit-state-changing-entry-points, audit-technical-debt, audit-test-coverage]
---

# Audit Security Code Maturity

Rate the codebase on nine categories using a five-level scale (Missing, Weak, Moderate, Satisfactory, Strong), grounding each rating in file-level evidence, and turn the weakest categories into a prioritized improvement roadmap.

## Why This Is Best Practice

**Adopted by:** Trail of Bits includes a code-maturity scorecard in its smart contract audit reports and publishes the evaluation framework in Building Secure Contracts; maturity models such as OWASP SAMM apply the same idea at the program level.
**Impact:** Bug counts describe one audit snapshot; maturity describes how likely new bugs are to be introduced and caught. Weak testing, undocumented arithmetic, or centralized upgrade keys predict future incidents even when today's audit is clean.
**Why best:** A fixed category set with explicit rating rules makes assessments comparable across projects and over time, and prevents one strong area from masking a dangerous gap.

Sources: Trail of Bits, Building Secure Contracts — Code Maturity Evaluation; OWASP SAMM v2; trailofbits/skills code-maturity-assessor

## Steps

### 1. Discover

Collect project structure, contracts, tests and coverage, documentation, deployment and upgrade setup, and monitoring.

### 2. Assess the nine categories

1. **Arithmetic** — overflow protection, precision and rounding direction, documented formulas, edge-case tests.
2. **Auditing (logging & monitoring)** — events for all critical state changes, off-chain monitoring, incident response plan.
3. **Authentication / access controls** — privilege separation, role documentation, access-control tests, key-compromise scenarios.
4. **Complexity management** — function scope, cyclomatic complexity, inheritance depth, duplication.
5. **Decentralization** — centralization risks, upgrade control, timelocks, user opt-out from upgrades.
6. **Documentation** — specifications, NatSpec, architecture diagrams, invariants.
7. **Transaction ordering risks** — front-running/MEV exposure and mitigations, oracle manipulation.
8. **Low-level manipulation** — assembly, `delegatecall`, low-level calls; justified and tested?
9. **Testing & verification** — unit, integration, fuzz/invariant tests, formal verification, CI.

### 3. Gather evidence

For each category, search and read the code, cite files and lines, and ask the team about processes not visible in code (monitoring, key management).

### 4. Apply the rating logic

- Any weak criterion → **Weak**
- No weak criteria but some moderate criteria unmet → **Moderate**
- All moderate criteria met and some satisfactory criteria met → **Satisfactory**
- All satisfactory criteria met plus exceptional practices → **Strong**
- Not present → **Missing**

### 5. Report

Executive summary, scorecard of all nine categories, evidence per rating, and a roadmap ordered by risk reduction per effort.

## Rules

- Every rating cites evidence.
- One weak criterion caps the category at Weak.
- Unknowns are asked, not assumed satisfactory.
- All nine categories are rated — none skipped as "not applicable" without justification.
- The roadmap targets the weakest high-impact categories first.

## Examples

**Lending protocol:** Arithmetic — Moderate (checked math, but rounding direction undocumented); Decentralization — Weak (single EOA can upgrade instantly); Testing — Satisfactory (unit + invariant fuzzing in CI). Roadmap: multisig + timelock on upgrades first, then document rounding.

**NFT drop:** Low-level manipulation — Strong (none used); Auditing — Missing (no events on admin mint); Documentation — Weak (no specification).

## Common Mistakes

- **Averaging away a critical gap** — a single weak criterion must dominate.
- **Rating from README claims** rather than code.
- **Ignoring off-chain processes** such as monitoring and key management.
- **Turning the scorecard into a bug list** — maturity is about process and structure.

## When NOT to Use

- Finding specific vulnerabilities — use `review-smart-contract-security`.
- Non-blockchain codebases — adapt categories or use `audit-technical-debt` and OWASP SAMM.
- Preparing logistics for an imminent audit — use `plan-security-audit-preparation`.
