---
name: calculate-cvss-v4-vector
description: Use when a confirmed security vulnerability needs a CVSS v4.0 severity vector for an audit report, advisory, CVE, or bug tracker — and the temptation is to pick "High" everywhere, reuse CVSS v3.1 habits like Scope or UI Required, or guess a numeric score directly.
source: FIRST, "Common Vulnerability Scoring System v4.0 Specification Document" (2023); FIRST CVSS v4.0 User Guide and Examples (first.org/cvss); FIRST CVSS v4.0 calculator; trailofbits/skills cvss-scoring (CC-BY-SA-4.0)
tags: [cvss, vulnerability-severity, security-reporting, risk-scoring, advisory, cve]
related: [validate-security-finding, triage-vulnerability-report, audit-dependency-vulnerabilities, design-threat-model]
---

# Calculate CVSS v4 Vector

Extract the security-relevant facts from the vulnerability description first, then score each CVSS v4.0 base metric in order with a one-line justification, flag assumptions, and get the numeric score from the official FIRST calculator rather than computing it by hand.

## Why This Is Best Practice

**Adopted by:** CVSS is maintained by FIRST and used by NVD, CVE Numbering Authorities, GitHub Security Advisories, and most vendor PSIRTs; v4.0 (released November 2023) is the current version.
**Impact:** Inconsistent scoring misprioritizes remediation and erodes trust in advisories. The most frequent errors are carried-over v3.1 concepts — e.g., putting race conditions in Attack Complexity instead of the new Attack Requirements metric — and inflating every impact metric to High.
**Why best:** Fact extraction before scoring prevents anchoring on emotive language; per-metric justification makes the vector reviewable; the v4.0 score is derived from a lookup over equivalence classes, so the official calculator is the reliable source of the number.

Sources: FIRST CVSS v4.0 Specification (2023); FIRST CVSS v4.0 User Guide; trailofbits/skills cvss-scoring

## Steps

### 1. Confirm it is a vulnerability

CVSS applies to exploitable security weaknesses. If the input is a code-quality or design concern with no security impact, say so instead of fabricating metrics.

### 2. Extract facts

Vulnerable component; access route; privileges needed; user interaction; prerequisites (configuration, race, on-path position); what the attacker achieves; the vulnerable-system boundary and any systems outside it affected; exploit maturity if known.

### 3. Score exploitability metrics

- **AV** (N/A/L/P) — where the *attack* launches from, not where the component lives. Local privilege escalation in a network daemon is AV:L.
- **AC** (L/H) — High only when the attacker must defeat security-enhancing mechanisms (ASLR, DEP) or obtain target-specific secrets.
- **AT** (N/P) — Present when deployment-specific conditions are needed: non-default configuration, race condition, on-path position. New in v4.0.
- **PR** (N/L/H) — privileges before exploitation.
- **UI** (N/P/A) — Passive for involuntary interaction (viewing a page); Active for a deliberate action (installing, clicking through a warning).

### 4. Score impact metrics independently

Vulnerable system: **VC, VI, VA**. Subsequent systems: **SC, SI, SA**. Justify each separately; use the reasonable worst case, not the absolute worst case. A dependency or dedicated database can be part of the vulnerable system.

### 5. Flag uncertainty

If an exploitability metric cannot be determined, ask. If an impact metric is ambiguous, choose the most defensible value and mark it `[ASSUMED]`.

### 6. Produce the vector and score link

Assemble `CVSS:4.0/AV:_/AC:_/AT:_/PR:_/UI:_/VC:_/VI:_/VA:_/SC:_/SI:_/SA:_` and link the FIRST calculator with the vector applied. Add Threat or Environmental metrics only when you have that information.

## Rules

- Facts before metrics.
- Every metric has a one-line justification.
- No v3.1 vocabulary (Scope, UI:Required, unprefixed C/I/A) — translate explicitly if the input uses it.
- Reasonable worst case, not absolute worst case.
- Do not hand-compute the numeric score.
- CVSS measures severity, not deployment-specific risk.

## Examples

**Stored XSS in an admin panel, attacker is a low-privilege user:** AV:N/AC:L/AT:N/PR:L/UI:P/VC:N/VI:N/VA:N/SC:L/SI:L/SA:N — impact lands in the victim's browser (subsequent system); viewing the page is passive interaction.

**Race-condition privilege escalation in a local service:** AV:L/AC:L/AT:P/PR:L/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N — the race belongs in AT, not AC.

## Common Mistakes

- **"Network service, so AV:N"** for a local exploit.
- **Putting prerequisites in AC** — they belong in AT.
- **All impacts High** because the bug feels serious.
- **Ignoring subsequent systems** — or counting dependencies as subsequent by default.
- **Quoting a hand-computed score.**

## When NOT to Use

- CVSS v3.1 is explicitly required — use that specification's rules.
- The finding is not yet confirmed — use `validate-security-finding` first.
- Organization-specific risk prioritization — combine CVSS with exposure and asset value (e.g., EPSS, SSVC) instead.
