---
name: optimize-fuzzing-campaign-coverage
description: Use when a fuzzing campaign is running but has plateaued, finds nothing, or nobody knows what code it actually reaches — before adding more CPU — and when deciding how to keep fuzzing continuously (OSS-Fuzz, ClusterFuzzLite, CI fuzzing) instead of as a one-off.
source: Klees et al., "Evaluating Fuzz Testing" (ACM CCS 2018); Google OSS-Fuzz documentation — code coverage, Fuzz Introspector, ClusterFuzzLite (google.github.io/oss-fuzz); LLVM source-based code coverage documentation (clang.llvm.org/docs/SourceBasedCodeCoverage.html); Trail of Bits Testing Handbook, coverage analysis (appsec.guide); trailofbits/skills coverage-analysis, ossfuzz, fuzzing-dictionary (CC-BY-SA-4.0)
tags: [fuzzing, code-coverage, continuous-fuzzing, oss-fuzz, corpus, fuzz-blockers]
related: [write-fuzz-harness, apply-sanitizer-instrumented-testing, audit-test-coverage, design-ci-pipeline]
---

# Optimize Fuzzing Campaign Coverage

Measure coverage from the saved corpus after each campaign, read the report to find the blockers the fuzzer cannot pass, fix them with seeds, dictionaries, harness changes, or fuzzing-build patches, re-measure against the baseline, and run the improved harnesses continuously.

## Why This Is Best Practice

**Adopted by:** OSS-Fuzz generates per-project coverage reports and Fuzz Introspector specifically to find blockers; ClusterFuzzLite brings the same loop to CI. Klees et al. showed fuzzing evaluations are unreliable without repeated trials and proper measurement, and recommend coverage alongside bug counts.
**Impact:** Fuzzers commonly stall at a magic-value comparison, checksum, or unreached API while burning CPU. Coverage reports show the exact line where progress stops, turning "fuzz longer" into a targeted fix.
**Why best:** Live fuzzer statistics are noisy and fuzzer-specific; coverage computed from the corpus with standard tooling is reproducible and comparable across harness versions and fuzzers.

Sources: Klees et al., CCS 2018; OSS-Fuzz code coverage and Fuzz Introspector docs; LLVM SourceBasedCodeCoverage; Trail of Bits Testing Handbook; trailofbits/skills coverage-analysis

## Steps

### 1. Baseline

Build a coverage-instrumented binary (Clang `-fprofile-instr-generate -fcoverage-mapping`, GCC `--coverage`, `cargo fuzz coverage`). Run the current corpus through it and generate a report (`llvm-cov`, `gcovr`, `lcov`). Save the numbers.

### 2. Read the report for blockers

Look for:
- **Magic values and string compares** just before uncovered code → add dictionary entries or enable compare splitting/auto-dictionaries.
- **Checksums, signatures, hashes** → bypass or recompute in fuzzing builds.
- **Uncovered functions** never called by the harness → extend the harness or add a new one.
- **Deep states** needing a sequence of operations → interleaved/stateful harness, or seed inputs that reach the state.
- **Error paths taken early** for all inputs → seed with valid samples.

### 3. Apply one fix at a time

Change one thing (dictionary, seeds, harness, obstacle patch), rerun for a fixed time budget, and recompute coverage from the new corpus. Keep changes that move coverage; revert those that do not.

### 4. Repeat trials for decisions

When comparing fuzzers or harness versions, run multiple trials of equal length and compare distributions, not single runs.

### 5. Maintain the corpus

Minimize the corpus periodically (`-merge=1`, `afl-cmin`), keep it in version control or artifact storage, and add every crash reproducer and new interesting input.

### 6. Fuzz continuously

Enroll open-source projects in OSS-Fuzz, or run ClusterFuzzLite / scheduled CI fuzzing: short fuzzing on every PR, longer batch runs nightly, coverage reports published, crashes filed automatically.

## Rules

- Measure coverage from the corpus, not live fuzzer stats.
- Read the uncovered lines before adding compute.
- Change one variable per iteration and compare against baseline.
- Use repeated trials for comparisons.
- Fuzzing runs continuously, not once.

## Examples

**Magic value:** Coverage stops at `if (memcmp(hdr, "RIFF", 4) == 0)`; adding `"RIFF"` and `"WAVE"` to the dictionary raises line coverage of the parser from 12% to 61% in the next hour.

**Unreached API:** The report shows `parse_extensions()` never executes because the harness only calls `parse_header()`. A second harness for the full message path finds an out-of-bounds read within a day.

## Common Mistakes

- **Adding cores instead of reading the report.**
- **Comparing single short runs** and drawing conclusions.
- **Huge unfocused dictionaries** (thousands of tokens) that dilute mutations.
- **Never minimizing or saving the corpus** — every run starts from scratch.
- **Treating coverage as the goal** — it is a proxy; bugs found still matter most.

## When NOT to Use

- No harness exists yet — use `write-fuzz-harness`.
- The campaign is actively finding new crashes — triage those first.
- Unit test coverage analysis — use `audit-test-coverage`.
