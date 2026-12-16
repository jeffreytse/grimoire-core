---
name: apply-sanitizer-instrumented-testing
description: Use when C, C++, Rust with unsafe or FFI, or other native code is tested or fuzzed without runtime memory and undefined-behavior checking — so buffer overflows, use-after-free, data races, uninitialized reads, and integer UB pass silently unless they happen to segfault.
source: Serebryany et al., "AddressSanitizer — A Fast Address Sanity Checker" (USENIX ATC 2012); Clang sanitizer documentation — AddressSanitizer, UndefinedBehaviorSanitizer, ThreadSanitizer, MemorySanitizer (clang.llvm.org/docs); google/sanitizers wiki; Trail of Bits Testing Handbook, "AddressSanitizer" (appsec.guide); trailofbits/skills address-sanitizer (CC-BY-SA-4.0)
tags: [sanitizers, addresssanitizer, undefined-behavior, memory-safety, data-races, ci-testing]
related: [write-fuzz-harness, review-c-cpp-memory-safety, review-unsafe-rust-code, design-ci-pipeline, fix-flaky-test]
---

# Apply Sanitizer-Instrumented Testing

Build dedicated sanitizer configurations (ASan+UBSan, TSan, MSan) of native code and run the test suite and fuzzers under them in CI, so memory errors and undefined behavior fail loudly at the faulting line instead of corrupting state silently.

## Why This Is Best Practice

**Adopted by:** Chromium, Firefox, LLVM, and OSS-Fuzz build and test with sanitizers continuously; OSS-Fuzz builds every fuzzer with ASan and UBSan by default. Sanitizers ship in Clang and GCC and are supported for Rust on nightly.
**Impact:** Sanitizers convert latent memory corruption — which may never crash in tests — into deterministic failures with allocation and free stack traces. ASan's paper reports roughly 2x average slowdown (USENIX ATC 2012), cheap enough for CI.
**Why best:** Without instrumentation, an out-of-bounds write that lands in padding passes every test. Valgrind finds similar bugs but is much slower; sanitizers are fast enough to combine with fuzzing.

Sources: Serebryany et al., USENIX ATC 2012; Clang sanitizer docs; google/sanitizers wiki; Trail of Bits Testing Handbook; trailofbits/skills address-sanitizer

## Steps

### 1. Choose sanitizer builds

- **ASan (+LSan)** — out-of-bounds, use-after-free, double free, leaks. Combine with **UBSan** (integer overflow on signed types, misaligned access, invalid shifts, null deref).
- **TSan** — data races; separate build (incompatible with ASan).
- **MSan** — uninitialized reads; requires all code, including dependencies, instrumented (Clang only).

### 2. Compile and link with flags

`-fsanitize=address,undefined -fno-omit-frame-pointer -g -O1` (or `-O2`) on both compile and link; make UBSan fatal with `-fno-sanitize-recover=undefined`.

### 3. Configure runtime options

`ASAN_OPTIONS=abort_on_error=1:detect_leaks=1` for tests; `UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1`; symbolize with `llvm-symbolizer`. For fuzzing, disable fuzzer memory limits that conflict with ASan's shadow memory (`-rss_limit_mb=0`, AFL++ `-m none`) and consider `detect_leaks=0` to reduce noise.

### 4. Add CI jobs

One job per sanitizer configuration running unit and integration tests. Fail the build on any report.

### 5. Apply to fuzzing

Build every fuzz harness with ASan+UBSan; optionally run separate campaigns with MSan or TSan for relevant code.

### 6. Triage reports

Read the error type, faulting access stack, and allocation/free stacks. Reproduce with a minimal test; fix root cause; keep the test.

### 7. Handle suppressions sparingly

Suppress only third-party issues you cannot fix, with a comment and ticket. Never suppress your own code to make CI green.

## Rules

- Every native test suite has at least an ASan+UBSan CI job.
- Every fuzzer runs with sanitizers.
- Sanitizer reports fail the build.
- TSan and MSan run in their own builds.
- Never ship sanitizer builds to production.

## Examples

**Silent off-by-one:** A string builder writes one byte past a heap allocation; tests pass for years. ASan reports `heap-buffer-overflow WRITE of size 1` at the exact line on the first CI run.

**Data race:** TSan in CI flags concurrent unsynchronized writes to a stats counter that occasionally corrupted metrics; fixed with an atomic.

## Common Mistakes

- **Sanitizing only the compile step**, not linking.
- **Running sanitizers locally once** instead of continuously in CI.
- **Combining TSan with ASan** — incompatible.
- **MSan with uninstrumented dependencies** — floods of false positives.
- **Blanket suppressions** to quiet noise.
- **Shipping ASan builds** — the runtime weakens production security.

## When NOT to Use

- Pure memory-safe code with no unsafe/FFI (pure Go, Java, Python) — sanitizers add little.
- Production deployments — use hardening flags instead (e.g., `_FORTIFY_SOURCE`, stack protectors).
- Platforms without sanitizer support — use Valgrind or platform-specific tools.
