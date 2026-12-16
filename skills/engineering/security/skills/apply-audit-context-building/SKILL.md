---
name: apply-audit-context-building
description: Use when starting a security audit, threat model, or architecture review on unfamiliar code — before any bug hunting — and you need to know what each function assumes, what it guarantees, and which other code it silently depends on, so that later findings can be judged instead of guessed.
source: Trail of Bits, "Building Secure Contracts" and Testing Handbook (appsec.guide); Mark Dowd, John McDonald, Justin Schuh, "The Art of Software Security Assessment" (2006) — code comprehension strategies; Bertrand Meyer, "Object-Oriented Software Construction" (1997) — preconditions, postconditions, invariants; trailofbits/skills audit-context-building (CC-BY-SA-4.0)
tags: [security-audit, code-comprehension, assumptions, invariants, threat-modeling, unfamiliar-code]
related: [design-threat-model, apply-variant-analysis, audit-spec-to-code-compliance, audit-state-changing-entry-points, apply-assumption-surfacing]
---

# Apply Audit Context Building

Before hunting for vulnerabilities, build a written map of the code: per function, what must always be true, what it takes on faith, and what it needs from every function it calls — citing a line for each claim or recording it as an open question.

## Why This Is Best Practice

**Adopted by:** Professional security assessment firms (Trail of Bits, NCC Group, Include Security) run a dedicated comprehension phase before bug hunting; *The Art of Software Security Assessment* treats code-comprehension strategies (tracing, candidate-point, design-generalization) as the foundation of every review. Design-by-contract (Meyer) gives the vocabulary: preconditions, postconditions, invariants.
**Impact:** Most serious audit findings are not "dangerous call" patterns but broken assumptions that span functions — a limit that looks enforced because the value came from a function whose *name* suggests it was checked. Without a context map, reviewers either miss these or produce findings nobody can confirm.
**Why best:** Jumping straight to vulnerability hunting anchors on what looks scary and skips what is unverified. Separating "understand" from "judge" keeps the map honest and gives the hunting phase its best leads: assumptions that nothing establishes.

Sources: Dowd, McDonald & Schuh, *The Art of Software Security Assessment* (2006); Meyer, *Object-Oriented Software Construction* (1997); Trail of Bits, appsec.guide; trailofbits/skills audit-context-building

## Steps

### 1. Orient at the system level

List entry points, trust boundaries, privileged roles, external dependencies, and where state lives. Note which components are in scope and which are assumed trusted.

### 2. Analyze one function at a time

For each in-scope function, record four things:
- **Guarantees** — what is always true after it returns (cite the line that makes it so)
- **Assumptions** — what it takes on faith about inputs, state, callers, environment
- **Dependencies** — each callee and what this function needs from it
- **Open questions** — anything still unclear

### 3. Follow the calls — every path

Do not trust a callee's name. Read the callee, follow every path (error, early return, revert, fallthrough), and say what actually establishes each assumption. A `validated_len` returned from a function that only validates on one branch is not validated.

### 4. Mark unenforced assumptions explicitly

When the code counts on something and nothing anywhere makes it true, write `nothing found`. These are the highest-value handoff to the hunting phase.

### 5. Record cross-function rules

Collect invariants spanning several functions (ordering requirements, "must call init first", balance conservation, lock discipline), who can reach what, and where complexity clusters.

### 6. Preserve disagreement and uncertainty

Where two records conflict, quote both rather than reconciling them — the conflict is a fact about the code. Carry open questions forward; do not close them with a confident guess.

### 7. Hand off without verdicts

Deliver the dossier (index, unenforced assumptions, open questions) to the bug-hunting phase. Do not name vulnerabilities, rate severity, or propose fixes here.

## Rules

- Every claim cites a line or becomes an open question.
- Read callees; never infer behavior from names or comments.
- Follow failure paths, not just the success path.
- "Nothing found" is an answer — write it.
- No findings, severities, or fixes during context building.

## Examples

**C parser:** `parse_record()` assumes `hdr->len <= buf_size`. Tracing the caller shows `read_header()` checks `len < MAX_LEN` but never compares against the actual buffer size. The assumption is recorded as `nothing found` — the hunting phase later confirms a heap over-read.

**Smart contract:** `withdraw()` guarantees `balances[msg.sender]` decreases before the external call (line 88). It assumes `token.transfer` reverts on failure; following the token interface shows some tokens return `false` instead — recorded as an assumption established only for compliant tokens.

## Common Mistakes

- **Hunting during comprehension** — the map becomes a list of hunches and misses quiet assumptions.
- **Trusting names** — `checkedAdd`, `sanitize`, `isAuthorized` are claims, not proofs.
- **Happy-path tracing only** — most broken assumptions live on error paths.
- **Smoothing over conflicts** — reconciling two contradictory readings hides the bug.
- **Spending it on code you already know** — not worth the effort there.

## When NOT to Use

- The code is already well understood by the reviewer and documented.
- You have a specific bug in hand and want its siblings — use `apply-variant-analysis`.
- You need a verdict on a single reported finding — use `validate-security-finding`.
