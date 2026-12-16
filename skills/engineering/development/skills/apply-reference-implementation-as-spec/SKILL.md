---
name: apply-reference-implementation-as-spec
description: Use when the requirement is easier to point at than to describe — "make it work like this library", "port this module to Go", "match how that site behaves" — and the behavior lives in existing source code that should be read as a specification and reimplemented in another stack.
source: Michael Feathers, "Working Effectively with Legacy Code" (2004) — characterization of existing behavior; Fowler, "StranglerFigApplication" (martinfowler.com, 2004); Thariq Shihipar, Anthropic essays on clarifying unknowns for coding agents (claude.com blog); Neeeophytee/finding-unknowns-skills reference-hunt (MIT)
tags: [reference-implementation, porting, specification, reimplementation, ai-coding-agents, requirements]
related: [apply-assumption-surfacing, apply-source-driven-development, write-implementation-plan, write-regression-test]
---

# Apply Reference Implementation As Spec

Read working code as the specification, write down its semantics — behaviors, guarantees, edge cases, deliberate versus incidental choices — get that summary confirmed, then reimplement the semantics in the target stack's own idioms and trace each behavior to where it is honored.

## Why This Is Best Practice

**Adopted by:** Ports and rewrites (strangler-fig migrations, cross-language library ports) routinely treat the existing system as the oracle; Feathers' characterization approach pins down what code actually does before changing it. Anthropic's Claude Code team describes pointing agents at working source as a way to convey requirements too intricate to write down.
**Impact:** A prose description of intricate behavior (retry timing, ordering, error precedence) loses detail; a screenshot loses everything below the surface. Source code holds the edge cases the requester never thought to mention.
**Why best:** Line-by-line transliteration copies the reference's accidents, bugs, and foreign idioms — and possibly its license. Extracting semantics first, confirmed by the requester, catches misreadings while they cost a conversation instead of a rewrite.

Sources: Feathers (2004); Fowler, "StranglerFigApplication"; Shihipar, Anthropic blog; Neeeophytee/finding-unknowns-skills

## Steps

### 1. Pin the reference and the dimension to copy

Get a concrete pointer — repo path, package and version, module, or URL. Ask which dimension matters: behavior, structure, API shape, or visual system. Copying the wrong dimension is the most common failure.

### 2. Check the license

Note the reference's license. Extracting behavior is fine; copying code verbatim from an incompatible license is not.

### 3. Write a semantics summary before any code

- Behaviors and guarantees: inputs, outputs, ordering, timing, retries, error handling, defaults.
- Edge cases the code handles explicitly (look at branches, guards, tests).
- Choices that look deliberate versus incidental.
- What won't translate to the target stack, with a proposed equivalent.

### 4. Get the summary confirmed

Show it to the requester. This is where "no, we don't want that caching behavior" surfaces cheaply.

### 5. Reimplement semantics in native idioms

Follow the target codebase's conventions for structure, naming, and error handling. Do not transliterate.

### 6. Prove equivalence where possible

Port the reference's tests or write characterization tests that run the same inputs through both and compare outputs.

### 7. Close the loop

List each behavior from the summary and where the new code honors it, plus every conscious divergence and why.

## Rules

- The reference defines *what*; the target codebase defines *how*.
- No code before a confirmed semantics summary.
- If the reference is buggy or inconsistent, surface it — don't faithfully reproduce the bug.
- Respect licenses; extract behavior, not text.
- Every divergence is listed, not hidden.

## Examples

**Cross-language port:** "Make our Go client retry like the Python SDK." Summary: exponential backoff with full jitter, max 3 attempts, retries only on 429/5xx and connection resets, honors `Retry-After`, never retries non-idempotent POST without an idempotency key. Requester drops the `Retry-After` cap. Go version uses `context.Context` cancellation instead of the SDK's timeout parameter — listed as a divergence.

**Reference bug found:** The reference parser silently accepts a trailing comma that its own docs forbid. Flagged; requester chooses strict behavior.

## Common Mistakes

- **Transliteration** — Python idioms in Go, or class hierarchies in a functional codebase.
- **Copying the wrong layer** — matching the UI pixel-for-pixel when the user wanted its interaction model.
- **Skipping confirmation** — the misreading is found after the implementation is done.
- **Inheriting bugs** — treating every quirk as a requirement.
- **Unlisted divergences** — reviewers assume parity that isn't there.

## When NOT to Use

- The requirement is simple enough to state in a sentence — just state it.
- Only a screenshot or marketing page is available — treat it as a visual reference, not a spec.
- You are calling the reference as a dependency rather than reimplementing it.
