---
name: review-c-cpp-memory-safety
description: Use when security-reviewing native C or C++ userspace code — parsers, network daemons, file-format handlers, libraries taking untrusted input — for buffer overflows, use-after-free, integer overflow and truncation, uninitialized memory, format strings, type confusion, and race conditions.
source: SEI CERT C Coding Standard and CERT C++ Coding Standard; MITRE CWE Top 25 Most Dangerous Software Weaknesses (2024); Dowd, McDonald & Schuh, "The Art of Software Security Assessment" (2006); Microsoft and Google Chrome security teams on memory-safety share of vulnerabilities (2019–2020); trailofbits/skills c-review and modern-cpp (CC-BY-SA-4.0)
tags: [c-cpp, memory-safety, buffer-overflow, use-after-free, integer-overflow, security-review]
related: [apply-sanitizer-instrumented-testing, write-fuzz-harness, audit-secret-zeroization, validate-security-finding, apply-variant-analysis]
---

# Review C Cpp Memory Safety

Fix the threat model, split the code into bounded review units, ask every bug-class question of every unit, track which questions were answered, and confirm suspected bugs dynamically with sanitizers before reporting.

## Why This Is Best Practice

**Adopted by:** Microsoft (2019) and the Chromium project (2020) each reported that roughly 70% of their serious security bugs are memory-safety issues; CISA/NSA memory-safety guidance (2022–2023) and CWE Top 25 consistently list out-of-bounds write, use-after-free, and out-of-bounds read near the top. CERT C/C++ standards codify the rules reviewers apply.
**Impact:** Memory corruption in code reachable from untrusted input typically yields remote code execution or information disclosure — the most severe class of finding.
**Why best:** Unstructured "read the code and look for bugs" saturates: reviewers check the first functions carefully and skim the rest. A unit × bug-class ledger makes coverage measurable and gaps explicit, and sanitizer confirmation removes false positives.

Sources: Microsoft MSRC, "A proactive approach to more secure code" (2019); Chromium, "Memory safety" (chromium.org); NSA, "Software Memory Safety" (2022); CWE Top 25 (2024); CERT C/C++; Dowd et al. (2006); trailofbits/skills c-review

## Steps

### 1. Fix the threat model

Remote unauthenticated, local unprivileged, or both. This decides which entry points and inputs are attacker-controlled.

### 2. Enumerate review units

Split functions into units of bounded size (split very large functions at syntactic seams). Identify shared-state structures and platform APIs actually used.

### 3. Ask each bug-class question of each unit

- **Bounds** — every index, `memcpy`/`strcpy`/`sprintf`, pointer arithmetic checked against the real buffer size?
- **Integer** — overflow, signedness, truncation (64→32, size_t→int) before allocation or indexing?
- **Lifetime** — use-after-free, double free, dangling references/iterators, returning pointers to locals, ownership on error paths?
- **Initialization** — uninitialized reads, partially initialized structs copied to users?
- **Format strings** — user data as format argument?
- **Type confusion** — unchecked casts, unions, `reinterpret_cast`, variant tags?
- **Concurrency** — data races, TOCTOU on files, signal handler safety, lock ordering?
- **Error handling** — unchecked return values from `malloc`, `read`, parsers; cleanup paths leaving state inconsistent?

### 4. Keep a coverage ledger

Record (unit × question) as answered with evidence or not checked. Report coverage as questions answered, never as "functions reviewed."

### 5. Sweep classes with no hits

For each bug class with zero findings, confirm whether it was swept and clean, or never looked at.

### 6. Confirm dynamically

Reproduce suspected bugs with a unit test or harness under ASan/UBSan/MSan/TSan; fuzz complex parsers (`write-fuzz-harness`).

### 7. Recommend structural fixes

Bounds-checked containers (`std::span`, `std::array::at` in hardened builds), RAII and smart pointers for ownership, checked arithmetic helpers, compiler hardening (`-D_FORTIFY_SOURCE=3`, `-fstack-protector-strong`, hardened libc++ modes), and modern C++ idioms over manual memory management.

## Rules

- Threat model first; attacker-controlled inputs drive priorities.
- Every unit gets every applicable bug-class question.
- Coverage gaps are reported, not hidden behind a clean report.
- Suspected memory bugs are confirmed with sanitizers or a PoC.
- Recommend eliminating the bug class, not only the instance.

## Examples

**Truncation to overflow:** `uint32_t n = hdr->count; buf = malloc(n * sizeof(rec));` — multiplication overflows on 32-bit `size_t`; later loop writes `hdr->count` records. Confirmed with ASan heap-buffer-overflow; fix with `calloc`-style checked multiplication and an upper bound.

**UAF on error path:** On parse failure, `conn->buf` is freed but `conn` stays in the active list; the next event writes into it. TSan/ASan confirms; fix by transferring ownership to a single cleanup function.

## Common Mistakes

- **Skimming after the first few files** — coverage silently collapses.
- **Reviewing only success paths** — lifetime bugs concentrate on error paths.
- **Reporting unconfirmed "possible overflows."**
- **Treating a partial run as complete.**

## When NOT to Use

- Kernel drivers and modules — they need kernel-specific threat models.
- Managed or memory-safe languages — use the language's review guidance; for Rust use `review-unsafe-rust-code`.
- Secret wiping concerns — use `audit-secret-zeroization`.
