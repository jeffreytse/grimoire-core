---
name: audit-secret-zeroization
description: Use when reviewing C, C++, or Rust code that holds keys, seeds, passwords, tokens, or other secrets in memory, and you need to confirm every copy is wiped on every exit path — including copies the compiler made and wipes the optimizer may have deleted as dead stores.
source: CERT C Secure Coding Standard MSC06-C, "Beware of compiler optimizations"; CWE-14, "Compiler Removal of Code to Clear Buffers"; CWE-226, "Sensitive Information in Resource Not Removed Before Reuse"; C11 Annex K memset_s and C23 memset_explicit; Yang et al., "Dead Store Elimination (Still) Considered Harmful" (USENIX Security 2017); trailofbits/skills zeroize-audit (CC-BY-SA-4.0)
tags: [zeroization, secrets-in-memory, dead-store-elimination, cryptography, memory-hygiene, cwe-14]
related: [apply-key-management, apply-cryptographic-storage, prevent-timing-side-channels, review-c-cpp-memory-safety, review-unsafe-rust-code]
---

# Audit Secret Zeroization

Inventory every in-memory secret and its copies, confirm each is wiped with a non-elidable primitive on every path that releases it, and verify in compiler output that the wipe survives optimization.

## Why This Is Best Practice

**Adopted by:** CERT C (MSC06-C) and MITRE (CWE-14, CWE-226) document the problem; OpenSSL (`OPENSSL_cleanse`), libsodium (`sodium_memzero`), BoringSSL, the Linux kernel (`memzero_explicit`), and Rust's `zeroize` crate exist specifically because plain `memset` is unreliable. FIPS 140-3 requires zeroization of sensitive security parameters.
**Impact:** Lingering secrets leak through core dumps, swap, hibernation files, uninitialized-memory bugs, and memory-disclosure vulnerabilities like Heartbleed. Yang et al. found dead-store elimination removing scrubbing code across widely used projects.
**Why best:** A `memset` before `free` looks correct in review and disappears at `-O2`. Only a non-elidable wipe plus evidence from IR/assembly proves the secret is actually gone.

Sources: CERT MSC06-C; CWE-14; CWE-226; ISO C11 Annex K, C23 `memset_explicit`; Yang et al., USENIX Security 2017; FIPS 140-3; trailofbits/skills zeroize-audit

## Steps

### 1. Inventory secrets

List types and variables holding keys, seeds, nonces, passwords, session tokens, and decrypted plaintext. Include struct fields and heap buffers.

### 2. Trace copies

Follow each secret through assignments, by-value passing, returns, struct copies, `realloc`, string conversions, serialization buffers, and logging. Every copy needs its own wipe — or must be eliminated.

### 3. Check every release path

For each secret, confirm a wipe on normal return, error returns, exceptions/panics, early `goto` cleanup, and object destruction. The wipe must dominate all exits.

### 4. Use a non-elidable primitive

Acceptable: `explicit_bzero`, `memset_s`, `memset_explicit` (C23), `SecureZeroMemory`, `OPENSSL_cleanse`, `sodium_memzero`, Rust `zeroize`/`ZeroizeOnDrop`, `secrecy`. Plain `memset`/`bzero`/`= {0}` before free or scope end is not acceptable.

### 5. Verify in compiler output

Emit LLVM IR or assembly at `-O1`/`-O2`/`-O3`; confirm the wipe is present. If it vanishes at `-O1`, it is simple dead-store elimination. Also look for secrets spilled to the stack or left in registers.

### 6. Reduce the attack surface

Allocate secrets in locked memory (`mlock`/`sodium_malloc`), disable core dumps for secret-handling processes, avoid immutable string types (Java `String`, Python `str`) for passwords where a mutable byte buffer is available.

### 7. Report with evidence

Per finding: secret, location, category (missing wipe, wipe optimized away, copy not wiped, missing on error path, stack/register retention), and IR/asm evidence where claimed.

## Rules

- Every secret and every copy is wiped on every exit path.
- Only non-elidable wipe primitives count.
- "Optimized away" claims require IR or assembly evidence.
- Prefer types that wipe on drop/destruction over manual calls.
- Minimize copies before adding wipes.

## Examples

**Dead store:** `uint8_t key[32]; derive(key); use(key); memset(key, 0, 32); return;` — the `memset` disappears at `-O2`. Fix: `explicit_bzero(key, 32);` and confirm in assembly.

**Missing error path:** `if (decrypt(...) != OK) return ERR;` skips the cleanup label that wipes the plaintext buffer → route all exits through cleanup.

**Rust copy:** `let k: [u8; 32] = secret.key;` copies the array out of a `Zeroizing` wrapper; the copy is never wiped → borrow instead of copying.

## Common Mistakes

- **`memset` before `free`** — the classic dead store.
- **Wiping the original, not the copies.**
- **Ignoring `realloc`** — the old block retains the secret.
- **Forgetting panics/exceptions** — unwinding skips manual wipes.
- **Claiming success from source review alone.**

## When NOT to Use

- Managed languages where you cannot control memory placement — focus on minimizing lifetime and using provided secure types instead.
- Secrets at rest in storage — use `apply-cryptographic-storage`.
- Timing leaks of secrets — use `prevent-timing-side-channels`.
