---
name: validate-security-patch
description: Use when a security fix, remediation commit, or AI-generated patch exists and must be independently verified before merge — the original PoC "no longer works" is the only evidence, and nobody has checked root-cause variants, unchanged legitimate behavior, or that reverting the patch brings the bug back.
source: Project Zero, "0day In the Wild" incomplete-patch analyses (2020–2022); Andreas Zeller, "Why Programs Fail" (2nd ed., 2009) — cause verification by intervention; NIST SP 800-40 Rev. 4 (2022) — patch verification; trailofbits/skills post-patch-validation and prove-patch (CC-BY-SA-4.0)
tags: [patch-validation, security-fix, regression, variant-testing, three-arm-proof, evidence]
related: [fix-security-vulnerability, apply-variant-analysis, write-regression-test, apply-evidence-before-completion, review-security-diff]
---

# Validate Security Patch

Pin the vulnerable baseline and the patched revision, then run the same harness against both: exploit and root-cause variants must fail on base and pass on patch, benign controls and unaffected behavior must pass on both, and reverting the patch must reproduce the failure.

## Why This Is Best Practice

**Adopted by:** Project Zero's analyses of in-the-wild exploits highlight incomplete patches as a recurring cause of repeat 0-days; NIST SP 800-40 treats patch verification as a required step. Causal verification by intervention (apply → effect disappears, revert → effect returns) is the standard debugging proof (Zeller).
**Impact:** A patch that blocks the original PoC but not a trivially modified variant gives false assurance and a public roadmap to the bug. Patches can also break legitimate behavior or introduce a new vulnerability nearby.
**Why best:** The original PoC failing only proves that one input is blocked. A three-arm comparison (base fails, patch passes, revert fails again) proves the patch is the cause; variant and behavior checks prove it is complete and safe.

Sources: Project Zero "0day In the Wild"; Zeller, *Why Programs Fail* (2009); NIST SP 800-40 Rev. 4 (2022); trailofbits/skills post-patch-validation, prove-patch

## Steps

### 1. Pin revisions

Record immutable commits for the vulnerable base and the patch. Never validate an uncommitted, moving tree. Do not edit the patch during validation.

### 2. Read the patch without the author's conclusion

Review the finding, diff, callers, sibling paths, error and cleanup paths, and existing tests independently.

### 3. Plan evidence by kind

| Kind | Base | Patch |
|------|------|-------|
| exploit (original PoC as a safety assertion) | fails | passes |
| variant (distinct root-cause manifestation) | fails | passes |
| control (benign use of changed component) | passes | passes |
| behavior (unaffected output, compared exactly) | — | identical to base |
| security (adjacent checks for new vulns) | passes | passes |
| suite (project tests, sanitizers, short fuzz run) | — | passes |

Derive variants from the root cause (sibling call sites, alternate encodings, error paths, teardown, concurrency), not cosmetic payload changes. Use at least two distinct failing representatives for a bug class.

### 4. Use one harness for both sides

Same harness source and command on both revisions; the harness must not know which side it runs on. Make it emit a marker proving the input reached the asserted code.

### 5. Run the three-arm proof

Base fails, patch passes, full revert of the patch fails again — and the reverted tree equals the original base.

### 6. Classify outcomes honestly

Timeouts, setup failures, missing markers, or ambiguous output are evidence gaps, never passes. A trustworthy failure on the patch is a finding.

### 7. Report

Verdict, receipts (commands, stdout/stderr, exit codes), variants covered, gaps, and explicitly unproven limits. Return failures to the patch author for a new attempt.

## Rules

- Same harness, both revisions, blind to side.
- Variants come from the root cause.
- Controls must pass on both sides.
- Gaps are never relabeled as passes.
- Revert must bring the failure back.
- Validators do not edit the patch.

## Examples

**Incomplete patch caught:** Patch adds a length check in `parse_v1()`. Variant: same record via `parse_v2()` path still overflows on patch → patch fails validation; returned with the variant test.

**Behavior regression caught:** A patch escaping HTML in comments also escapes Markdown code blocks; exact-output behavior check on a benign fixture differs from base → flagged before merge.

## Common Mistakes

- **"The PoC no longer works, ship it."**
- **Different harnesses per side**, so differences reflect the harness.
- **Treating timeouts as passes.**
- **Variants that are cosmetic payload tweaks** of the original.
- **Validating the author's narrative instead of the code.**

## When NOT to Use

- No patch exists yet — use `fix-security-vulnerability`.
- Remote or production systems — this executes code locally against pinned revisions.
- You lack authorization to run the repository's code or tests.
