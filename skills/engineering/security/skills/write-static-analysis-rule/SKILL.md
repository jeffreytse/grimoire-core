---
name: write-static-analysis-rule
description: Use when a bug pattern, vulnerability, or banned API should be caught automatically in every future change — after finding a bug worth preventing, when enforcing a security convention, or when porting an existing Semgrep/CodeQL rule to another language — and an untested rule would drown developers in false positives or silently miss variants.
source: Semgrep documentation, "Writing rules" and "Testing rules" (semgrep.dev/docs); GitHub CodeQL documentation, "Writing CodeQL queries" and query test framework (codeql.github.com/docs); Bessey et al., "A Few Billion Lines of Code Later" (CACM, 2010); Sadowski et al., "Lessons from Building Static Analysis Tools at Google" (CACM, 2018); Trail of Bits Testing Handbook, Semgrep and CodeQL chapters (appsec.guide); trailofbits/skills semgrep-rule-creator, semgrep-rule-variant-creator, static-analysis (CC-BY-SA-4.0)
tags: [static-analysis, sast, semgrep, codeql, taint-analysis, custom-rules, false-positives]
related: [apply-variant-analysis, design-secure-sdlc, design-ci-pipeline, validate-security-finding, apply-convention-codification]
---

# Write Static Analysis Rule

Write the test file first — vulnerable cases that must match and safe look-alikes that must not — then build the rule (preferring taint/data-flow mode for source-to-sink bugs) until every test passes, and only then simplify.

## Why This Is Best Practice

**Adopted by:** Google (Tricorder), Meta (Infer/Zoncolan), and GitHub (CodeQL) all run custom rules in code review; Semgrep and CodeQL ship built-in rule testing frameworks with `ruleid:`/`ok:` annotations and expected-result files.
**Impact:** Google's experience is that developers ignore analyzers whose effective false-positive rate is high — Sadowski et al. report a target of under 10% — and Coverity's lessons (Bessey et al.) show that noisy checkers get disabled. A tested rule turns one found bug into permanent prevention.
**Why best:** Pattern rules match syntax, not meaning — `eval($X)` hits both `eval(user_input)` and `eval("1+1")`. Taint rules with explicit sources, sinks, and sanitizers model the actual vulnerability, and test-first development keeps precision measurable.

Sources: Semgrep docs (rule syntax, testing, taint mode); CodeQL docs; Bessey et al., CACM 2010; Sadowski et al., CACM 2018; Trail of Bits Testing Handbook; trailofbits/skills semgrep-rule-creator

## Steps

### 1. Define the bug precisely

Write the root cause, sources (where untrusted data enters), sinks (where it becomes dangerous), and sanitizers/guards that make it safe. Start from a real instance when you have one.

### 2. Write the tests first

One test file per rule with:
- vulnerable cases annotated `ruleid:` (Semgrep) or expected results (CodeQL), including different coding styles, aliases, and wrappers
- safe cases annotated `ok:` — sanitized input, constant arguments, safe alternative APIs
- boundary cases — the sink called through a helper, data passing through a collection

### 3. Inspect how the tool parses the code

Dump the AST (Semgrep `--dump-ast`) or explore the CodeQL database to see what the pattern must match; skipping this produces patterns that miss syntactic variants.

### 4. Choose the mode

Taint/data-flow mode for "untrusted data reaches dangerous operation." Structural pattern mode for API misuse that needs no data flow (banned function, missing flag).

### 5. Iterate to 100% passing

Run the rule's tests after every change. "Most tests pass" is not done — every failing case is either a false positive or a false negative in production.

### 6. Run on real code and triage

Run on the target codebase(s); read every match. Add sanitizers or `pattern-not` exclusions for confirmed false positives, and add the case to the test file.

### 7. Optimize last

Simplify patterns only after all tests pass, re-running tests after each simplification.

### 8. Ship and document

One rule per file with id, message stating the risk and the fix, severity, CWE, and references. Run it in CI on every PR. To port to another language, re-do steps 2–5 with idiomatic test cases for that language rather than translating syntax.

## Rules

- No rule without tests; tests include safe look-alikes.
- 100% test pass before shipping.
- Prefer taint mode for data-flow bugs.
- Avoid generic/regex modes when a language parser exists.
- Every match on real code is read before shipping.
- Messages tell developers what is wrong and how to fix it.

## Examples

**From a found bug:** An SSRF via `requests.get(request.args["url"])`. Taint rule: source `flask.request.*`, sink first argument of `requests.*`, sanitizer `is_allowed_url(...)`. Tests: three vulnerable forms (direct, via variable, via f-string), two safe (allowlisted, constant URL). Runs on the monorepo: 5 matches, 4 real.

**Port to Go:** Rewrite tests in idiomatic Go (`http.Get(r.URL.Query().Get("u"))`, `net/url` parsing) before adapting the rule — Go's variants differ from Python's.

## Common Mistakes

- **Pattern too broad** — matches every call to the API.
- **Only vulnerable test cases** — false positives go unnoticed until developers revolt.
- **Pattern too specific** — matches the exact found line and nothing else.
- **Premature optimization** — clever patterns that break edge cases.
- **Vague messages** — "possible issue" with no fix guidance.

## When NOT to Use

- Running existing rulesets — use the tool's standard configuration.
- One-off investigation where no recurrence is expected — a grep may do.
- Finding siblings of a bug right now — start with `apply-variant-analysis`, then codify its final query here.
