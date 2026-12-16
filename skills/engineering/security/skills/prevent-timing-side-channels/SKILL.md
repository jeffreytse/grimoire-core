---
name: prevent-timing-side-channels
description: Use when implementing or reviewing code that processes secrets — signatures, encryption, key exchange, key derivation, MAC or token comparison — and it branches on secret data, indexes tables with secrets, divides by secret-derived values, or compares secrets with early-exit equality.
source: Paul Kocher, "Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems" (CRYPTO 1996); Daniel J. Bernstein, "Cache-timing attacks on AES" (2005); Reparaz, Balasch & Verbauwhede, "Dude, is my code constant time?" (DATE 2017); KyberSlash disclosures (2023–2024); BearSSL, "Constant-Time Crypto" (bearssl.org); trailofbits/skills constant-time-analysis and constant-time-testing (CC-BY-SA-4.0)
tags: [constant-time, timing-attack, side-channel, cryptography, secret-dependent-branch, dudect]
related: [apply-cryptographic-storage, apply-key-management, review-api-sharp-edges, validate-cryptographic-implementation, audit-secret-zeroization]
---

# Prevent Timing Side Channels

Make execution time and memory-access pattern independent of secret data — no secret-dependent branches, table indices, divisions, or early-exit comparisons — and verify it in the compiled output and by measurement, not just in source.

## Why This Is Best Practice

**Adopted by:** Constant-time coding is a baseline requirement in BearSSL, libsodium, BoringSSL, and the NIST post-quantum reference implementations; every mainstream language ships a constant-time compare (`hmac.compare_digest`, `crypto.timingSafeEqual`, `subtle.ConstantTimeCompare`, `MessageDigest.isEqual`).
**Impact:** Timing attacks have recovered RSA and DH keys (Kocher 1996), AES keys via cache timing (Bernstein 2005), and post-quantum Kyber secrets via secret-dependent division (KyberSlash). Remote, network-observable variants exist.
**Why best:** Source review alone is insufficient — compilers turn branchless source into branches, and division instructions are variable-time on many CPUs. Combining a coding discipline with assembly inspection and statistical testing catches what each misses.

Sources: Kocher (1996); Bernstein (2005); Reparaz et al. (2017); KyberSlash (kyberslash.cr.yp.to); BearSSL constant-time notes; trailofbits/skills constant-time-analysis

## Steps

### 1. Mark what is secret

Keys, nonces, plaintexts, intermediate key-derived values, passwords, MACs before verification. Everything downstream of a secret is secret.

### 2. Remove secret-dependent control flow

Replace `if (secret_bit) x = a; else x = b;` with masked selection: `mask = -bit; x = (a & mask) | (b & ~mask)`. Avoid early `return` or `break` on secret conditions.

### 3. Remove secret-dependent memory access

No table lookups indexed by secrets (classic AES T-tables). Use bitsliced/arithmetic implementations or scan the whole table with masked selection.

### 4. Remove variable-time arithmetic

Avoid `/` and `%` on secret operands; use multiply-shift (Barrett) reductions verified over the full input range. Be wary of variable-time multiply and shifts on some architectures.

### 5. Use constant-time comparison for secrets

Compare MACs, tokens, and password hashes with the platform's constant-time function — never `==`, `memcmp`, or string equality.

### 6. Inspect the compiled output

Compile at several optimization levels (including `-Os`/`-Oz`) and target architectures; look for conditional branches, `div`/`idiv`, and secret-indexed loads in the secret-handling functions. A constant divisor that one compiler strength-reduces may become a real division on another.

### 7. Measure

Run a statistical timing test (dudect-style fixed-vs-random input classes with Welch's t-test) or a dynamic taint tool (Valgrind-based ctgrind/TIMECOP) on the routines. For high assurance, use formal tools (ct-verif, Jasmin, FaCT).

### 8. Re-verify fixes and record the configuration

Re-run the sweep on the fix across all compilers and levels. Report results with the compiler, architecture, and optimization level that produced them.

## Rules

- No branch, index, or division depends on a secret.
- Secrets are compared only with constant-time functions.
- Verify in assembly or bytecode, not only in source.
- Test multiple compilers, targets, and optimization levels.
- Prefer a vetted library over hand-rolled constant-time code.

## Examples

**Token check:** `if (provided == expected)` on an API token in Python → `hmac.compare_digest(provided, expected)`.

**KyberSlash-style division:** `t = (secret * 2 + q/2) / q` compiled to `idiv` on some targets → replaced with a multiply-shift constant verified exhaustively over the coefficient range.

**Exponentiation:** square-and-multiply branching on key bits → Montgomery ladder with constant-time conditional swap.

## Common Mistakes

- **Trusting source-level branchlessness** — the optimizer reintroduces branches.
- **Testing one compiler at `-O2`** and declaring victory.
- **Hand-rolled compare loops** with early exit.
- **Forgetting cache timing** — secret-indexed lookups leak even without branches.
- **Applying this to public data** — wasted effort; focus on secret paths.

## When NOT to Use

- Code that processes only public data.
- Applications calling a vetted high-level crypto library correctly — the library owns the guarantee; review usage instead.
- Power/EM side channels on hardware — these need masking and lab measurement beyond timing.
