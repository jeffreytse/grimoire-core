---
name: review-unsafe-rust-code
description: Use when security-reviewing a Rust crate or service — especially one with `unsafe` blocks, FFI, raw pointers, `#[repr(packed)]`, atomics, or async code handling untrusted input — and "the compiler checked it" is being treated as proof of safety.
source: The Rustonomicon (doc.rust-lang.org/nomicon); Rust API Guidelines and Unsafe Code Guidelines (rust-lang.github.io); RustSec Advisory Database (rustsec.org); Xu et al., "Memory-Safety Challenge Considered Solved? An In-Depth Study with All Rust CVEs" (ACM TOSEM, 2021); Qin et al., "Understanding Memory and Thread Safety Practices and Issues in Real-World Rust Programs" (PLDI 2020); trailofbits/skills rust-review (CC-BY-SA-4.0)
tags: [rust, unsafe-rust, memory-safety, ffi, panic-dos, concurrency]
related: [review-c-cpp-memory-safety, apply-sanitizer-instrumented-testing, write-fuzz-harness, audit-secret-zeroization, validate-security-finding]
---

# Review Unsafe Rust Code

Audit every `unsafe` block as a proof obligation — state its safety invariants and check that safe callers cannot violate them — then cover the hazards the borrow checker never proves absent: panics on untrusted input, atomics ordering, deadlocks, FFI boundaries, and trait-implementation assumptions.

## Why This Is Best Practice

**Adopted by:** The Rust project's own guidance (Rustonomicon, `// SAFETY:` comment convention, Clippy's `undocumented_unsafe_blocks`) treats unsafe as a contract the author must justify; RustSec tracks soundness advisories across the ecosystem; tools like Miri and cargo-geiger exist to find and measure unsafe.
**Impact:** Empirical studies of Rust CVEs (Xu et al., Qin et al.) found that memory-safety bugs in Rust concentrate in unsafe code and at the safe/unsafe boundary — often a safe public API that lets callers trigger undefined behavior inside an unsafe block. Panics on attacker input are a common denial-of-service class.
**Why best:** Safe Rust's guarantees hold only if every unsafe block upholds its invariants for all safe inputs. Reviewing unsafe as local code misses the real question: can any safe caller break it?

Sources: Rustonomicon; Unsafe Code Guidelines; RustSec; Xu et al., TOSEM 2021; Qin et al., PLDI 2020; trailofbits/skills rust-review

## Steps

### 1. Fix the threat model and inventory features

Remote vs local attacker. Record whether the crate has `unsafe`, FFI, concurrency, async, packed representations, or filesystem I/O — these select which hazard groups apply.

### 2. Review each unsafe block as a contract

For each block: what invariants must hold (pointer validity, alignment, initialization, aliasing, lifetime, `Send`/`Sync`)? Is there a `// SAFETY:` justification? Can any safe public function reach it with inputs that violate those invariants? A safe fn that can cause UB is unsound even if no current caller does.

### 3. Check the FFI boundary

Ownership transfer, null and length checks on foreign pointers, string encoding (`CStr` vs `CString`), panics unwinding across `extern "C"` (undefined or abort), and lifetimes of buffers passed to C.

### 4. Check panic reachability on untrusted input

`unwrap`, `expect`, indexing, slicing, integer overflow in release vs debug, `RefCell` borrow panics, and division by zero reachable from attacker data → denial of service. Panics in `Drop` during unwinding abort the process.

### 5. Check concurrency hazards safe Rust permits

Atomic ordering (load/store sequences that should be a single RMW, `Relaxed` where `Acquire/Release` is needed), lock ordering deadlocks, holding a `std::sync::Mutex` across `.await`, and TOCTOU on filesystem operations.

### 6. Check trait and generic assumptions

Unsafe code trusting user-implemented traits (`Ord`, `Hash`, `Iterator::size_hint`, `Borrow`) to behave; `unsafe impl Send/Sync` correctness; packed-field references.

### 7. Confirm dynamically

Run Miri on unsafe-heavy tests, sanitizers (ASan/TSan via nightly) on FFI code, and cargo-fuzz on parsers. Check dependencies with `cargo audit`.

## Rules

- Every unsafe block has stated invariants and a check that safe callers cannot violate them.
- Unsound safe APIs are findings even without a current exploit path.
- Panics reachable from untrusted input are DoS findings.
- "The compiler caught it" never covers unsafe, panics, deadlocks, or atomics.
- Confirm suspected UB with Miri or sanitizers.

## Examples

**Unsound safe API:** `pub fn get(&self, i: usize) -> &T { unsafe { self.ptr.add(i).as_ref().unwrap() } }` — no bounds check; any safe caller can read out of bounds. Fix: check `i < self.len` or make the function `unsafe` with documented preconditions.

**Panic DoS:** A protocol parser does `let len = buf[0] as usize; &buf[1..1 + len]` — a short packet panics the worker thread. Fix: `buf.get(1..1 + len).ok_or(Error::Truncated)?`.

## Common Mistakes

- **Skipping review because unsafe is rare** — one unsound block undermines the crate.
- **Treating `// SAFETY:` comments as proof** rather than claims to verify.
- **Ignoring safe-Rust hazards** — panics, deadlocks, atomics.
- **Reviewing unsafe locally** without asking what safe callers can pass in.

## When NOT to Use

- Pure C/C++ code — use `review-c-cpp-memory-safety`.
- Smart-contract Rust (Solana, NEAR, ink!) — use a chain-specific review.
- Secret memory hygiene (`zeroize`) — use `audit-secret-zeroization`.
