---
name: audit-spec-to-code-compliance
description: Use when an authoritative specification — whitepaper, RFC, protocol spec, design doc, or a README's stated guarantees — exists alongside the code that should implement it, and you need to know which requirements hold, which the code contradicts, which are missing, and what the code does that no document mentions.
source: IEEE/ISO/IEC 29148:2018 — requirements engineering and verifiability; RFC 2119 / RFC 8174 — requirement keywords; NIST SP 800-160 Vol. 1 — verification of security requirements; trailofbits/skills spec-to-code-compliance (CC-BY-SA-4.0)
tags: [specification-compliance, requirements-traceability, security-audit, protocol-review, conformance, documentation]
related: [apply-audit-context-building, audit-documentation-drift, write-tech-spec, review-security-diff, validate-security-finding]
---

# Audit Spec-to-Code Compliance

Split the specification into individually checkable requirements, find where each one is (or should be) enforced, check it on every path, give each a verdict with evidence, and then search the other direction for behavior the spec never mentions.

## Why This Is Best Practice

**Adopted by:** Requirements traceability is mandated in ISO/IEC/IEEE 29148 and safety/security standards (DO-178C, NIST SP 800-160). Protocol and smart-contract audits routinely check implementations against whitepapers and RFCs, because a divergence from the authoritative document is a defect by definition.
**Impact:** The most dangerous divergence is a requirement enforced on the tested paths but not on one rarely exercised path — it survives precisely because nobody tested it. Undocumented constraints break silently when the next engineer changes code they did not know anything depended on.
**Why best:** Generic bug hunting cannot see "the code does X but the spec promises Y" — only a requirement-by-requirement comparison finds it, and the reverse pass catches undocumented behavior.

Sources: ISO/IEC/IEEE 29148:2018; RFC 2119/8174; NIST SP 800-160 Vol. 1 Rev. 1 (2022); trailofbits/skills spec-to-code-compliance

## Steps

### 1. Collect the authoritative documents

Identify which documents are binding (client spec, published whitepaper, RFC) versus informational (roadmaps, blog posts). Divergence from a binding document is a defect; from an informational one it may be stale prose.

### 2. Extract atomic requirements

Split prose into single checkable statements with an ID, the source quote, and its strength (MUST/SHOULD/MAY per RFC 2119). Flag requirements too vague to check — that is itself a documentation finding.

### 3. Locate enforcement for each requirement

Search where it would be enforced: the function itself, modifiers/decorators, base classes, middleware, callers that pre-check. Record the searches you ran.

### 4. Check every path

Read the enforcement, its callees, and its callers. Confirm the requirement holds on all paths, including error, admin, upgrade, and batch paths.

### 5. Assign a verdict

- **implemented** — holds on all paths
- **partial** — holds on common paths, fails on at least one (often the most serious)
- **contradicted** — code does the opposite
- **stronger-than-spec** — code enforces an undocumented constraint
- **absent** — no enforcement found; attach the searches tried
- **undecidable** — spec too vague to check

### 6. Try to refute each divergence

Before reporting, re-read the code and the document independently (ideally by a different reviewer) to knock down misreadings. Keep only divergences that survive.

### 7. Run the reverse pass

List significant behaviors in the code — fees, privileged actions, state transitions, limits — that no document mentions.

### 8. Rate by consequence

Severity is impact, not textual distance: a rounding difference that drains funds outranks a MUST satisfied by different means. Pure doc drift with no behavioral effect is a docs ticket.

## Rules

- One requirement per check; one verdict per requirement.
- "Absent" requires a record of what was searched.
- Partial compliance is reported, never rounded up to implemented.
- Divergences must survive an independent refutation attempt.
- Do both directions: spec→code and code→spec.
- Severity follows consequence.

## Examples

**Partial:** Spec: "Withdrawals MUST respect the 24-hour timelock." `withdraw()` checks it; `emergencyWithdrawBatch()` does not. Verdict: partial — high severity.

**Stronger-than-spec:** Spec allows any token amount; code reverts above `2^128`. Works today but undocumented → document it or remove it.

**Undecidable:** "The system SHALL be secure against replay." No nonce scheme specified → finding against the document.

## Common Mistakes

- **Checking by function name** — a promising name is not enforcement.
- **Treating "not found" as "absent"** without recording the search.
- **Checking only the spec→code direction.**
- **Inferring the spec from the code**, then checking the code against itself.
- **Batch-checking thirty requirements shallowly** — check each in depth or explicitly mark it unchecked.

## When NOT to Use

- No documentation of intended behavior exists — build context with `apply-audit-context-building` first.
- General bug hunting where the spec is silent.
- Keeping docs current for readers — use `audit-documentation-drift`.
