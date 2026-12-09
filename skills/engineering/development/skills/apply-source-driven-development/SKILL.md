---
name: apply-source-driven-development
description: Use when writing code against a library, framework, SDK, cloud service, or API — especially with an AI assistant — and there's a risk of using outdated syntax, deprecated functions, or invented options because the implementation relies on memory instead of the current official documentation for the version actually in use.
source: Addy Osmani agent-skills (source-driven-development) and Matt Pocock skills (research), MIT; Ji et al., "Survey of Hallucination in Natural Language Generation," ACM Computing Surveys (2023); Spracklen et al., "We Have a Package for You!" (USENIX Security 2025) — package hallucination
tags: [official-documentation, version-pinning, ai-hallucination, library-usage, research-first, dependency-management]
related: [apply-lateral-reading, write-tech-spec, design-agent-context, apply-verification-status-reporting, design-supply-chain-security]
---

# Apply Source-Driven Development

Before using a library or API, confirm the installed version, read the official documentation for that version, and cite the source for each non-obvious decision — rather than coding from memory.

## Why This Is Best Practice

**Adopted by:** Checking official docs and changelogs for the pinned version is standard engineering practice; AI-coding guidance from tool vendors (and documentation-retrieval tools such as Context7 and MCP doc servers) exists because models trained on older data produce outdated code. Agent-workflow collections (Addy Osmani's agent-skills, Matt Pocock's research skill) make "ground in primary sources" an explicit step.
**Impact:** Surveys of language-model hallucination (Ji et al., 2023) document that models confidently generate plausible but false content, including APIs. Spracklen et al. (USENIX Security 2025) found that code-generating models recommend non-existent packages at measurable rates — a real supply-chain risk ("slopsquatting") — which checking official sources prevents.
**Why best:** The alternative — trusting memory or the first blog post found — introduces deprecated patterns, wrong signatures and security risks that surface only at runtime. Reading the versioned primary source is faster than debugging guessed code.

Sources: addyosmani/agent-skills `source-driven-development`; mattpocock/skills `research`; Ji et al., ACM Computing Surveys 55(12) (2023); Spracklen et al., "We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs," USENIX Security (2025)

## Steps

### 1. Identify the exact version

Read the lockfile or manifest (`package.json`/lockfile, `go.mod`, `pyproject.toml`, `Cargo.lock`) to find the version in use. Note major-version differences from what you remember.

### 2. Go to the primary source

Use, in order: official documentation for that version, the official changelog/migration guide, the library's source code and type definitions, official examples. Treat blog posts, forum answers and AI memory as leads to verify, not sources.

### 3. Verify every API you use

Confirm each function, option and import path exists in that version with the signature you plan to use. Check for deprecation notices and recommended replacements.

### 4. Verify packages before installing

Confirm a package's name, publisher and repository on the official registry before adding it; check it is maintained and widely used. Never install a package only because a model suggested it.

### 5. Cite in the work

Record the source for non-obvious choices: a comment with a doc link, the PR description, or a research note in the repo. If you couldn't verify something, say so explicitly.

### 6. Test against the real thing

Run the code (unit test, quick script) to confirm behavior matches the docs.

## Rules

- Know the installed version before writing code against a library.
- Official, versioned documentation is the source of truth.
- Verify every API and package exists before using it.
- Cite sources for non-obvious decisions; flag what's unverified.
- Run the code to confirm.

## Examples

**Adding routing to a React app:** The lockfile shows `react-router` v7, but the assistant suggests v5's `<Switch>`. Checking the v7 docs shows `<Routes>` and the framework-mode APIs; the migration guide confirms `<Switch>` was removed in v6. The code uses the v7 API, with the doc link in the PR description.

## Common Mistakes

- **Coding from memory:** outdated APIs from older versions.
- **Trusting suggested packages:** installing a hallucinated or typo-squatted name.
- **Blog posts as authority:** examples for a different version.
- **No citation:** reviewers can't check why an unusual option was used.
- **Never running it:** docs misread, bug ships.

## When NOT to Use

- Core language features you use daily and that are stable.
- Throwaway prototypes where exact correctness doesn't matter yet — verify before productionizing.
- Evaluating the trustworthiness of non-technical claims — use `apply-lateral-reading`.
