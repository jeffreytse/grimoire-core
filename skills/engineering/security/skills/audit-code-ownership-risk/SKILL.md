---
name: audit-code-ownership-risk
description: Use when you need to know who really maintains security-sensitive code (auth, crypto, secrets, payments, permissions) — e.g. before a reorg or departure, when CODEOWNERS looks stale, or after an incident in code nobody understood — and want evidence from version-control history rather than org charts.
source: Avelino et al., "A Novel Approach for Estimating Truck Factors" (IEEE ICPC, 2016); Bird et al., "Don't Touch My Code! Examining the Effects of Ownership on Software Quality" (ESEC/FSE, 2011); Meneely & Williams, "Secure Open Source Collaboration — An Empirical Study of Linus' Law" (ACM CCS, 2009); OpenSSF Scorecard (maintained/code-review checks); GitHub Docs, "About code owners"; openai/skills security-ownership-map (Apache-2.0)
tags: [bus-factor, code-ownership, git-history, codeowners, security-risk, knowledge-concentration]
related: [audit-single-points-of-failure, write-codebase-threat-model, design-code-review-process, apply-pair-programming, design-repository-layout]
---

# Audit Code Ownership Risk

Mine version-control history to map people to sensitive files, compute bus factor and staleness for each sensitive area, compare the result with declared owners, and turn concentrations of knowledge into concrete review, pairing, and documentation actions.

## Why This Is Best Practice

**Adopted by:** Bus-factor ("truck factor") analysis is a standard software-engineering metric used in empirical research and in open-source health tooling (OpenSSF Scorecard, CHAOSS); GitHub and GitLab CODEOWNERS make ownership enforceable in review, but only if it matches reality.
**Impact:** Empirical studies associate weak ownership (many minor contributors, no clear owner) with more defects (Bird et al., 2011), and code reviewed by fewer experienced developers with more vulnerabilities (Meneely & Williams, 2009). Sensitive code with a bus factor of one, or no recent maintainer, is where security fixes stall and risky changes slip through review.
**Why best:** Org charts and CODEOWNERS describe intent; commit history describes who actually understands the code. Evidence-based mapping finds hidden owners, orphaned modules, and drift before an incident or departure exposes them.

Sources: Avelino et al. (2016); Bird et al. (2011); Meneely & Williams (2009); OpenSSF Scorecard; GitHub CODEOWNERS docs

## Steps

### 1. Define scope and window

Pick the repository (or monorepo subtree) and a history window — typically 12–24 months for "current" ownership, full history for "who ever knew this". Normalize identities (mailmap: one person, many emails) and exclude bots (dependency updaters, release automation) and merge commits.

### 2. Tag sensitive paths

Write explicit rules mapping path patterns to sensitivity tags: `**/auth/**` → auth, `**/crypto/**` → crypto, `**/*.pem`, `**/secrets/**` → secrets, payment, permission, sandbox, deserialization, IaC/IAM. Review the rules with the security owner; default rules miss product-specific hotspots.

### 3. Build the people-to-file map

From `git log --numstat` (or equivalent), count per file and per person: commits, lines changed, last-touch date. Optionally weight by recency so long-gone authors decay. Ignore "glue" files (lockfiles, CI config, formatting-only sweeps) and very large commits that touch hundreds of files — they distort ownership.

### 4. Compute risk signals per sensitive area

- **Bus factor** — minimum number of people who together account for most (e.g., >50%) of the changes; 1 is a red flag.
- **Staleness** — time since the last meaningful change by anyone still active.
- **Orphaned** — top contributors have left or not committed in the window.
- **Hidden owner** — one person controls a large share of a sensitive tag but is not a declared owner.
- **Co-change clusters** — files that change together; ownership should follow the cluster, not the folder.

### 5. Compare with declared ownership

Diff the evidence against CODEOWNERS, service catalogs, and on-call rotations. Flag areas where declared owners have never committed, or where active maintainers are undeclared and therefore not required reviewers.

### 6. Prioritize and act

Rank areas by sensitivity × (low bus factor, staleness, drift). For each top item, assign one action: add a second owner and require their review, schedule pairing or a walkthrough, write or refresh the design doc/runbook, update CODEOWNERS, or plan a refactor that reduces the surface. Set a date to re-run the audit (quarterly or before reorganizations).

### 7. Handle the data responsibly

Ownership maps are about knowledge risk, not individual performance. Share aggregated findings, avoid ranking people by output, and keep raw per-person exports access-controlled.

## Rules

- Evidence from history, validated against declared ownership.
- Normalize identities and exclude bots and bulk commits before computing anything.
- Sensitivity rules are explicit and reviewed, not implicit defaults.
- Every high-risk finding gets an owner-level action and a date.
- Never use the map as a productivity ranking.

## Examples

**Auth module before a departure:** `services/auth/**` — 78% of changes in 18 months by one engineer who is leaving; CODEOWNERS lists a team alias whose other members have no commits there. Bus factor 1, hidden owner, drift. Actions: two engineers pair on the next three auth changes, the leaving engineer records a design walkthrough, CODEOWNERS updated to named reviewers, re-audit in one quarter.

**Orphaned crypto helper:** `lib/crypto/legacy_sign.go` last touched 26 months ago by someone no longer at the company; still imported by the token service. Flagged as orphaned sensitive code; scheduled replacement with the standard library signer and added to the threat model.

## Common Mistakes

- **Counting bot or formatting commits** — inflates the wrong "owners".
- **Folder-based ownership only** — misses co-change clusters that span folders.
- **Trusting CODEOWNERS as truth** — it is the hypothesis being tested.
- **Unnormalized identities** — one person counted as three, faking a healthy bus factor.
- **Publishing per-person leaderboards** — turns a risk tool into a surveillance tool.
- **Findings with no action** — the map alone changes nothing.

## When NOT to Use

- Non-software single points of failure (people, vendors, accounts) — use `audit-single-points-of-failure`.
- Designing the review process itself — use `design-code-review-process`.
- Repos with very short history or a single contributor — the answer is already known.
