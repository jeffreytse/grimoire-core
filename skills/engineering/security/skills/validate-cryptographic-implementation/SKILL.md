---
name: validate-cryptographic-implementation
description: Use when implementing, wrapping, or auditing a cryptographic primitive or protocol library (AES-GCM, ChaCha20-Poly1305, ECDSA, EdDSA, ECDH, RSA, HKDF) and passing a few known-answer tests is the only evidence it rejects malformed, malicious, or edge-case inputs correctly.
source: Google/C2SP Project Wycheproof (github.com/C2SP/wycheproof); NIST Cryptographic Algorithm Validation Program (CAVP) known-answer tests; Bleichenbacher (CRYPTO 1998) and invalid-curve attacks literature; Trail of Bits Testing Handbook, "Wycheproof" (appsec.guide); trailofbits/skills wycheproof and vector-forge (CC-BY-SA-4.0)
tags: [cryptography, test-vectors, wycheproof, known-answer-tests, edge-cases, crypto-validation]
related: [prevent-timing-side-channels, apply-property-based-testing, apply-mutation-testing, write-fuzz-harness, apply-cryptographic-storage]
---

# Validate Cryptographic Implementation

Test crypto code not only against known-answer vectors but against curated attack and edge-case vectors — invalid curve points, malleable signatures, bad padding, wrong tag lengths — and require that every invalid input is rejected exactly as specified.

## Why This Is Best Practice

**Adopted by:** Project Wycheproof (started at Google, now maintained under C2SP) is integrated into the test suites of BoringSSL, Go's crypto, Bouncy Castle, and many other libraries; NIST CAVP known-answer tests are required for FIPS validation.
**Impact:** Wycheproof vectors uncovered real bugs in major libraries — Wycheproof's own documentation reports issues in OpenJDK, Bouncy Castle, and the `elliptic` npm package, including invalid-curve and signature-malleability bugs. Accepting an input the spec rejects can enable key recovery, forgeries, or consensus splits between implementations.
**Why best:** Known-answer tests prove the happy path computes the right output; they say nothing about rejecting hostile inputs, which is where cryptographic attacks live. Curated attack vectors encode decades of published attacks in a reusable form.

Sources: C2SP Wycheproof; NIST CAVP; Bleichenbacher (1998); Biehl, Meyer & Müller, invalid-curve attacks (CRYPTO 2000); Trail of Bits Testing Handbook; trailofbits/skills wycheproof

## Steps

### 1. Map implemented constructions to vector sets

List each algorithm, parameter set, and encoding you implement (e.g., AES-GCM 128/256 with 96-bit IV, ECDSA P-256 with DER signatures, X25519). Select the matching vector files.

### 2. Run known-answer tests first

Use NIST CAVP or RFC test vectors to confirm basic correctness before attack vectors.

### 3. Build a vector-driven test harness

Load each vector group, configure the primitive from group attributes (key size, IV size, curve), and assert the result per vector: `valid` must succeed with the expected output, `invalid` must be rejected, `acceptable` may go either way but must be a deliberate, documented choice.

### 4. Investigate every failure by its flags

Vector flags name the attack class (e.g., signature malleability, invalid point, modified tag, padding). Treat each failure as a potential vulnerability, not a test nuisance.

### 5. Cover what vectors miss

Add property-based tests (`decrypt(encrypt(m)) == m`, signature over random messages verifies), differential testing against a reference implementation, and fuzzing of parsers (DER, PEM, point decoding).

### 6. Check test strength with mutation testing

Mutate comparisons, bounds, and checks in the implementation; any surviving mutant reveals a check your vectors do not exercise — add a vector or test that kills it.

### 7. Run in CI permanently

Pin the vector version, run on every change, and fail the build on any mismatch.

## Rules

- Known-answer tests are necessary, not sufficient.
- Every `invalid` vector must be rejected.
- `acceptable` outcomes are documented decisions.
- Every vector failure is triaged as a possible vulnerability.
- Vector suites run in CI on every change.

## Examples

**ECDSA:** A verifier accepts signatures with a non-canonical DER length encoding and high-`s` values. Wycheproof flags BER encoding and malleability; for a blockchain client this would cause consensus disagreement. Fix: strict DER parsing and low-`s` enforcement.

**ECDH:** Shared-secret computation accepts a public point not on the curve → invalid-curve vectors fail → add point validation before scalar multiplication.

**AES-GCM:** Implementation accepts truncated 4-byte tags → modified-tag vectors pass verification → enforce minimum tag length.

## Common Mistakes

- **Only happy-path KATs.**
- **Skipping vector groups** for parameters "we don't use" that are still reachable via the API.
- **Ignoring `acceptable` cases** without a decision.
- **Treating vectors as complete** — they cover known attacks only; fuzz and property-test too.

## When NOT to Use

- Applications calling a vetted library through a high-level API — test your usage, not the library.
- Novel or experimental algorithms with no published vector sets — use formal analysis and expert review.
- Timing side channels — use `prevent-timing-side-channels`.
