---
name: review-api-sharp-edges
description: Use when designing or reviewing a library API, SDK, configuration schema, or cryptographic interface that other developers will call — and the secure usage depends on them reading docs carefully, choosing the right algorithm, passing the right flag, or checking a return value, so the easy path could be the insecure one.
source: Rico Mariani, "The Pit of Success" (2003) and Brad Abrams, Framework Design Guidelines (2nd ed., 2008); Matthew Green & Matthew Smith, "Developers are Not the Enemy! The Need for Usable Security APIs" (IEEE S&P Magazine, 2016); Yasemin Acar et al., "Comparing the Usability of Cryptographic APIs" (IEEE S&P, 2017); Daniel J. Bernstein et al., NaCl design rationale (2012); trailofbits/skills sharp-edges (CC-BY-SA-4.0)
tags: [api-design, misuse-resistance, footguns, secure-defaults, cryptographic-api, configuration]
related: [apply-secure-defaults, apply-illegal-states-unrepresentable, apply-jwt-security, prevent-timing-side-channels, design-error-handling]
---

# Review API Sharp Edges

Evaluate an API or configuration surface for misuse resistance — find every place where a hurried developer following the path of least resistance ends up insecure — and redesign so the secure choice is the default or the only option.

## Why This Is Best Practice

**Adopted by:** NaCl/libsodium deliberately removed algorithm choice ("crypto_box" not "pick a cipher"); Google's Tink was designed around misuse-resistant primitives; Microsoft's framework guidelines codify the "pit of success." Usable-security research (Acar et al., Green & Smith) shows developers using lower-level crypto APIs produce more insecure code than those using simplified APIs.
**Impact:** Whole vulnerability classes are API-design failures: JWT `alg: none` and RS256→HS256 key confusion, non-constant-time MAC comparisons, ECB as a default mode, verification functions that return `false` that nobody checks.
**Why best:** Blaming users ("it's documented") doesn't scale — under deadline, developers copy-paste the first working example. Removing the footgun fixes every future caller at once.

Sources: Mariani/Abrams, Framework Design Guidelines (2008); Green & Smith (2016); Acar et al. (2017); Bernstein, Lange & Schwabe, "The security impact of a new cryptographic library" (2012); trailofbits/skills sharp-edges

## Steps

### 1. Enumerate the security-relevant surface

List every function, parameter, config key, environment variable, and default that affects authentication, authorization, cryptography, validation, or error handling.

### 2. Check each category of sharp edge

- **Algorithm/mode selection** — parameters like `algorithm`, `mode`, `cipher`, or attacker-influenced headers choosing primitives (JWT `alg`).
- **Dangerous defaults** — insecure defaults; zero, empty, null, or negative values with undefined or disabling meaning (`timeout=0`, `key=""`, `max_attempts=0`).
- **Primitive vs semantic types** — keys, nonces, ciphertexts, and signatures all typed as `bytes`/`string`, swappable without a type error.
- **Configuration cliffs** — one boolean or typo disables security (`verify_ssl: fasle`), magic values (`-1` = never expire), dangerous combinations accepted silently, env vars overriding security settings.
- **Silent failures** — verification returning `bool` instead of raising, "skip if no key," default substituted on parse error, empty catch around security calls.
- **Stringly-typed security** — roles, scopes, permissions, queries as free strings.
- **Look-alike safe/unsafe calls** — `==` vs constant-time compare; `load` vs `safe_load`.

### 3. Probe edge values

For each parameter, ask what happens with 0, empty, null, negative, maximum, wrong type, and wrong-but-same-typed value.

### 4. Model the confused developer

Assume maximum confusion: what does the first Stack Overflow answer do? What does autocomplete suggest? What happens if they ignore the return value?

### 5. Validate and rate

Confirm each sharp edge with a minimal misuse snippet. Rate by likelihood of misuse times impact.

### 6. Recommend structural fixes

Remove choice (one vetted algorithm), make secure the default, use distinct types per concept, raise on failure, validate config and reject dangerous combinations, deprecate loudly and force migration.

## Rules

- Secure usage must be the path of least resistance.
- Untrusted input never selects security mechanisms.
- No value of any parameter silently disables security.
- Security failures raise or fail closed; they never return a value that is easy to ignore.
- Distinct security concepts get distinct types.
- "It's documented" is not a mitigation.

## Examples

**OTP lifetime:** `verify_otp(code, lifetime=300)` treats `lifetime=0` as "no expiry." Fix: reject `lifetime <= 0` at construction.

**Signature verify:** `crypto.verify(data, sig)` returns `False` on failure; three call sites ignore the result. Fix: `verify()` raises `InvalidSignature`, and a separate `is_valid()` is clearly named.

**Halite vs raw libsodium:** Raw `crypto_box(msg, nonce, key)` lets callers swap nonce and key or reuse nonces; `seal(msg, EncryptionPublicKey)` makes the wrong key type a type error and manages nonces internally.

## Common Mistakes

- **"Advanced users need flexibility"** — exposing primitives to everyone.
- **Good default, no validation** — constructor defaults to SHA-256 but accepts `md5`.
- **Backward compatibility forever** — insecure defaults grandfathered indefinitely.
- **Reviewing implementation bugs instead** — this review is about the shape of the interface.

## When NOT to Use

- Hunting implementation bugs in code that uses an API — use a code review or `validate-security-finding`.
- Business-logic flaws unrelated to interface ergonomics.
- Configuring a specific framework's defaults — use `apply-secure-defaults`.
