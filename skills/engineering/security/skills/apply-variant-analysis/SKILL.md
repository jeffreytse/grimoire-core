---
name: apply-variant-analysis
description: Use when a vulnerability, logic bug, or dangerous pattern has just been found in one place and the question becomes "where else does this occur?" — before fixing only the reported instance — or when turning one known bug into a static-analysis query for its whole family.
source: Google Project Zero, "Root cause analyses" and variant-analysis posts (googleprojectzero.blogspot.com, 2019–2022); GitHub Security Lab, "Variant analysis" with CodeQL (securitylab.github.com); Microsoft MSRC, variant hunting with CodeQL (2018–2019); trailofbits/skills variant-analysis and trailmark-variant-neighborhood (CC-BY-SA-4.0); cloudflare/security-audit-skill security-audit unit-review variant search and history lens (MIT)
tags: [variant-analysis, root-cause, vulnerability-hunting, codeql, semgrep, static-analysis]
related: [write-static-analysis-rule, apply-audit-context-building, validate-security-finding, fix-security-vulnerability, write-regression-test]
---

# Apply Variant Analysis

Extract the root cause of a bug you already found, write a pattern that matches exactly that instance, then generalize it one element at a time until the matches stop being mostly real — and triage every candidate.

## Why This Is Best Practice

**Adopted by:** Google Project Zero publishes root-cause analyses specifically to enable variant hunting and has repeatedly found that in-the-wild 0-days were variants of previously patched bugs. Microsoft MSRC and GitHub Security Lab built their CodeQL programs around "find one, query for all." Trail of Bits treats variant analysis as a standard audit step.
**Impact:** One root cause usually has several manifestations, frequently outside the module where the first was found. Patching only the reported line leaves siblings that attackers find by diffing the patch.
**Why best:** Ad-hoc grepping either matches too little (exact string) or too much (whole API). The exact-match-then-generalize ladder makes every widening step attributable, so noise can be traced to the change that introduced it.

Sources: Project Zero blog, "0day 'In the Wild'" root-cause series; GitHub Security Lab, CodeQL variant analysis docs; MSRC blog, "Vulnerability hunting with Semmle QL" (2018); trailofbits/skills variant-analysis

## Steps

### 1. State the root cause, not the symptom

Write why the code is wrong ("length from the packet header is trusted as an allocation size") rather than what it does ("memcpy at line 142 overflows"). List the axes a variant could hide along: other identifiers for the same data, other sinks, other callers, other data types, null/empty/boundary values.

### 2. Write an exact match

Create a pattern (CodeQL, Semgrep, structural grep) that matches only the known instance. Run it. If it matches nothing, you have misunderstood the bug — stop and fix your understanding before widening.

### 3. Generalize one element at a time

Climb an abstraction ladder: concrete function → any function with the same sink → any sink in the class; literal source → any tainted source. After each single change, run the query and read every new match.

### 4. Stop at the noise threshold

When more than about half the new matches are false positives, back off the last generalization and add a targeted filter (sanitizer, guard, type) instead.

### 5. Search beyond the original module

Sweep the whole codebase, sibling repositories, vendored copies, and forks. Look at the git history of the original fix for similar patches elsewhere.

### 6. Triage every candidate

For each match decide real / not real with evidence (reachability, attacker control, existing guards), and attach a severity. Use `validate-security-finding` for anything non-obvious.

### 7. Report and lock in

Write up root cause, the query, true and false matches, and the patterns that failed. Commit the final query as a CI rule so the pattern cannot return.

## Rules

- Root cause before patterns.
- An exact match must hit before generalizing.
- One generalization per iteration; read all matches after each.
- Search the whole codebase, not just the original module.
- Every candidate gets a verdict; every true variant gets fixed or tracked.
- Ship the query as a regression rule.

## Examples

**Integer truncation:** A bug where a 64-bit size is cast to `uint32_t` before `malloc`. Exact match: that call. Generalize sink to any allocator → 9 matches, 3 real. Generalize source to any 64→32 cast flowing to an allocator → 40 matches, mostly noise → back off and add a filter for casts preceded by a bounds check. Final: 4 real variants, one in a different library.

**Missing authorization:** An admin endpoint lacks a role check. Exact match on that route; generalize to every route registered on the admin router without the middleware → two more unprotected endpoints.

## Common Mistakes

- **Narrow scope** — searching only the file or module of the first bug.
- **Pattern too specific** — matching one attribute name and missing the family.
- **Single class tunnel vision** — chasing one manifestation of a root cause that also appears as a different bug class.
- **Generalizing several elements at once** — noise can no longer be attributed.
- **Happy-path triage** — not trying null, empty, and boundary values on candidates.
- **No regression rule** — the same bug reappears next quarter.

## When NOT to Use

- Initial discovery with no bug in hand — use `apply-audit-context-building` or a domain review.
- Writing the fix itself — use `fix-security-vulnerability`.
- General code review without a known pattern.
