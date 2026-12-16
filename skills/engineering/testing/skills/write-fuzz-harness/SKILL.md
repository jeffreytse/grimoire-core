---
name: write-fuzz-harness
description: Use when code parses or processes untrusted input — file formats, network protocols, deserializers, decoders, crypto parsers, validators — and you want a coverage-guided fuzzer (libFuzzer, AFL++, cargo-fuzz, Atheris, Jazzer, Go native fuzzing, LibAFL) to find crashes, but have no harness yet or the existing harness is slow, non-deterministic, or stuck behind checksums and magic values.
source: LLVM libFuzzer documentation (llvm.org/docs/LibFuzzer.html); Google, "Fuzzing" guides and OSS-Fuzz "Ideal integration" (google.github.io/oss-fuzz); AFL++ documentation, "Fuzzing in depth"; Trail of Bits Testing Handbook, Fuzzing chapter (appsec.guide); Zeller et al., "The Fuzzing Book" (fuzzingbook.org); trailofbits/skills harness-writing, fuzzing-obstacles, fuzzing-dictionary, libfuzzer, aflpp, cargo-fuzz, atheris, ruzzy, libafl (CC-BY-SA-4.0)
tags: [fuzzing, fuzz-harness, coverage-guided-fuzzing, libfuzzer, afl, parser-security]
related: [optimize-fuzzing-campaign-coverage, apply-sanitizer-instrumented-testing, apply-property-based-testing, review-c-cpp-memory-safety, write-regression-test]
---

# Write Fuzz Harness

Write a small, fast, deterministic entry function that maps fuzzer bytes onto the target API, build it with sanitizers, seed it with a corpus and dictionary, and remove obstacles like checksums only in fuzzing builds.

## Why This Is Best Practice

**Adopted by:** Google's OSS-Fuzz continuously fuzzes over a thousand open-source projects and, per its documentation, has found tens of thousands of bugs; Chrome, the Linux kernel (syzkaller), Rust (`cargo fuzz`), Go (native fuzzing since 1.18), and Python (Atheris) all provide first-class harness entry points.
**Impact:** Coverage-guided fuzzing is among the most effective ways to find memory-safety and parsing bugs; the harness determines which code the fuzzer can reach at all.
**Why best:** Fuzzers are only as good as their harness. A harness that is slow, leaks state between runs, or never gets past a CRC check yields days of CPU with no coverage; a focused, deterministic harness compounds over every CI run.

Sources: LLVM libFuzzer docs; OSS-Fuzz docs; AFL++ docs; Trail of Bits Testing Handbook; Zeller et al., *The Fuzzing Book*; trailofbits/skills harness-writing

## Steps

### 1. Pick targets

Functions that accept external input and have many branches: parsers, decoders, deserializers, protocol state machines, validators, crypto encodings. Prefer narrow APIs over whole programs.

### 2. Write the minimal harness

- C/C++: `extern "C" int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Rust: `fuzz_target!(|data: &[u8]| { ... })`
- Python (Atheris), Java (Jazzer), Go (`func FuzzX(f *testing.F)`) equivalents.

Call the target, ignore expected errors, return.

### 3. Structure the input

Reject sizes that are meaningless (`if (size < 4) return 0;`). For typed APIs, split bytes into fields with a data provider (`FuzzedDataProvider`, `arbitrary` crate, Atheris `FuzzedDataProvider`). For multi-operation APIs, use the first byte to choose an operation sequence (interleaved harness).

### 4. Keep it deterministic and stateless

No time, randomness, threads, network, or global state carried between iterations; reset state each call. Free everything you allocate. Non-reproducible crashes are worthless.

### 5. Avoid false crashes

Never `abort()` or `exit()` in the harness on bad input; never assert things the target does not guarantee. Every crash should mean a target bug.

### 6. Build with sanitizers

ASan + UBSan at minimum for native code (`-fsanitize=fuzzer,address,undefined`). See `apply-sanitizer-instrumented-testing`.

### 7. Seed and guide

Provide a seed corpus of small valid inputs (test fixtures, spec examples). Add a dictionary of keywords, magic bytes, and delimiters (50–200 focused tokens) extracted from the spec, headers, or source.

### 8. Remove obstacles in fuzzing builds only

Bypass checksums, signatures, and time-seeded PRNGs under `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION` (C/C++) or `cfg(fuzzing)` (Rust). Then check whether skipping the check makes impossible states reachable — if so, recompute the checksum instead of skipping it.

### 9. Run, measure, iterate

Watch executions per second, coverage growth, and crash reproducibility. Every fixed crash becomes a regression test and a corpus entry.

## Rules

- One harness per API surface, small and fast.
- Deterministic: same input, same behavior.
- Crashes only come from target bugs.
- Always fuzz with sanitizers.
- Obstacle bypasses live only in fuzzing builds.
- Crashing inputs become regression tests.

## Examples

**Image decoder:** Harness calls `decode_png(data, size)` and frees the result; seed corpus from test fixtures; dictionary with `"IHDR"`, `"IDAT"`, `"IEND"`, `"\x89PNG"`. CRC check bypassed under the fuzzing macro. ASan finds a heap overflow in a chunk with zero width.

**Rust config parser:** `fuzz_target!(|cfg: Config| { let s = cfg.to_string(); assert_eq!(Config::parse(&s).unwrap(), cfg); })` using `arbitrary` — a round-trip property finds a quoting bug.

## Common Mistakes

- **Whole-program harnesses** that spawn processes or read files — slow and flaky.
- **Global state across iterations** — crashes that do not reproduce.
- **Harness-induced crashes** from asserts or exits on invalid input.
- **No sanitizers** — memory corruption goes unnoticed until it segfaults.
- **Skipping validation unconditionally** — false positives that cannot happen in production.

## When NOT to Use

- Pure functions with a clear invariant and a typed input space — `apply-property-based-testing` may be simpler.
- Code that never sees untrusted or complex input.
- A harness exists and coverage has plateaued — use `optimize-fuzzing-campaign-coverage`.
