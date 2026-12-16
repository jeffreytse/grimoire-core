---
name: validate-security-finding
description: Use when a suspected vulnerability — from a scanner, an AI agent, a fuzzer, or a reviewer — needs a defensible TRUE POSITIVE or FALSE POSITIVE verdict before it is reported, fixed, or escalated, and pattern-matching ("this looks dangerous") is the only evidence so far.
source: OWASP Benchmark project — true/false positive scoring methodology; MITRE CWE, weakness definitions and exploitation preconditions; Dowd, McDonald & Schuh, "The Art of Software Security Assessment" (2006) — data-flow tracing; trailofbits/skills fp-check and trailmark-finding-triage (CC-BY-SA-4.0); cloudflare/security-audit-skill security-audit VALIDATION-AND-REPORTING (MIT)
tags: [false-positive, vulnerability-verification, exploitability, data-flow, security-triage, proof-of-concept]
related: [triage-vulnerability-report, apply-variant-analysis, calculate-cvss-v4-vector, review-security-diff, apply-hypothesis-driven-debugging]
---

# Validate Security Finding

Restate the claim precisely, trace attacker-controlled data from source to sink, and pass the finding through explicit gates — reachability, real impact, proof, math bounds, environment — before calling it real.

## Why This Is Best Practice

**Adopted by:** Static-analysis programs (OWASP Benchmark, NIST SAMATE) measure tools by true- vs false-positive rates because unverified findings destroy trust in reports. Professional auditors require a demonstrated attack path before reporting; bug bounty programs reject reports lacking reachability or impact.
**Impact:** Automated and LLM-driven discovery produce many findings that fail on closer inspection — upstream validation, unreachable paths, or impossible arithmetic. Unverified findings waste fix effort and train teams to ignore security reports.
**Why best:** Gate-based verification forces evidence for each precondition of exploitation. It counters the known bias of both humans and LLMs toward seeing bugs and over-rating severity.

Sources: OWASP Benchmark (owasp.org/www-project-benchmark); NIST SAMATE; Dowd et al. (2006); trailofbits/skills fp-check

## Steps

### 1. Restate the claim

Write: exact bug ("heap overflow in `parse_header()` when `content_length > 4096`"), alleged root cause, trigger, claimed impact, and bug class. If you cannot restate it coherently, ask — many false positives collapse here.

### 2. Fix the threat model

Who is the attacker (unauthenticated remote, local user, tenant)? What can they already do? What privilege and sandbox does the code run in?

### 3. Choose depth

Standard verification for a single-component, well-known bug class with straightforward data flow. Deep verification for cross-component paths, concurrency/TOCTOU, logic bugs without a spec, or ambiguous claims.

### 4. Trace source to sink

Follow the data from the attacker's input through every caller, transformation, and check to the vulnerable operation. Record each validation encountered and whether it holds on every path.

### 5. Pass the six gates

| Gate | Pass requires |
|------|---------------|
| Process | Evidence documented for every step |
| Reachability | Attacker can reach and control the data at the sink |
| Real impact | Concrete security consequence (code execution, privilege escalation, data disclosure, integrity loss), not just a robustness issue |
| Proof | A PoC, failing unit test, or precise pseudocode demonstrates control, trigger, and impact |
| Math bounds | Arithmetic shows the vulnerable condition is actually possible given the checks |
| Environment | Platform protections (sandbox, type system, framework escaping) do not fully prevent it |

### 6. Argue the other side

Do a devil's-advocate pass: what would make this a false positive? Check common FP patterns — sanitization upstream, dead code, test-only paths, framework auto-escaping, unreachable configuration.

### 7. Issue the verdict

`TRUE POSITIVE — <description>` only if all gates pass; otherwise `FALSE POSITIVE — <gate failed and evidence>`. In batches, finish all verdicts, then check whether individually-failed findings chain into a viable attack.

## Rules

- Pattern recognition is not analysis — trace the data flow.
- Each instance is verified independently, even if similar code was vulnerable elsewhere.
- No verdict without evidence for every gate.
- A failed gate is documented with the line and reasoning that refutes it.
- Re-check rejected findings for exploit chains.

## Examples

**False positive via math:** "Integer underflow in `packet_handler.c:142`." Validation at line 98 ensures `packet_size >= 16`, so `packet_size - header_size >= 8`. Gate 5 fails → FALSE POSITIVE.

**True positive:** Semgrep flags `os.system(f"convert {name}")`. `name` comes from an upload filename, unsanitized; endpoint is unauthenticated; a PoC filename `a;id;.png` executes `id`. All gates pass → TRUE POSITIVE, command injection.

## Common Mistakes

- **"This looks unsafe"** reported without a traced path.
- **"Similar code was vulnerable"** — different callers, different guards.
- **"This is clearly critical"** — severity asserted without proof.
- **Skipping the environment gate** — ignoring sandboxing, ORM parameterization, or auto-escaping.
- **Rapid-fire batch triage** that verifies the first few findings and rubber-stamps the rest.

## When NOT to Use

- Hunting for new bugs — use `apply-audit-context-building` or `apply-variant-analysis`.
- Deciding whether an incoming external report deserves investigation at all — use `triage-vulnerability-report` first.
- Scoring an already-confirmed finding — use `calculate-cvss-v4-vector`.
