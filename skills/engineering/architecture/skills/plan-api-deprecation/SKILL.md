---
name: plan-api-deprecation
description: Use when retiring an API, library function, service, feature, or internal module that others still call — and old and new versions risk living side by side forever, callers aren't told or helped to move, or removal is attempted without knowing who still depends on it.
source: Titus Winters, Tom Manshreck & Hyrum Wright, "Software Engineering at Google" (O'Reilly, 2020), ch. 15 "Deprecation"; Hyrum's Law (Hyrum Wright); Semantic Versioning 2.0.0; Addy Osmani agent-skills (deprecation-and-migration) and pstack (principle-migrate-callers-then-delete-legacy-apis), MIT
tags: [deprecation, api-migration, legacy-code, hyrums-law, semantic-versioning, technical-debt]
related: [apply-strangler-fig-pattern, apply-parallel-change, apply-branch-by-abstraction, apply-change-impact-analysis, write-release-note, design-api-versioning-strategy]
---

# Plan API Deprecation

Retire an API deliberately: find every caller, provide the replacement and a migration path, migrate callers (yourself, when you can), and delete the old API — instead of letting both live on indefinitely.

## Why This Is Best Practice

**Adopted by:** Google's "Software Engineering at Google" dedicates a chapter to deprecation as a core engineering discipline; large codebases at Google, Meta and Microsoft use large-scale change tooling to migrate callers before deleting old APIs. Semantic Versioning, used across open-source ecosystems, standardizes signaling breaking removals with major versions after deprecation notices.
**Impact:** Winters, Manshreck and Wright explain that every system has maintenance cost, and old systems kept alongside new ones double that cost; Hyrum's Law observes that with enough users, every observable behavior of an API is depended on by somebody, so removal without migration breaks real callers. Planned deprecation turns removal into a managed, finite project.
**Why best:** The alternatives — leaving old APIs "deprecated" forever, or deleting them abruptly — either accumulate duplicate maintenance and confusion, or break callers. Owning the migration and deleting promptly keeps the codebase single-path.

Sources: Winters, Manshreck & Wright, "Software Engineering at Google" (2020), ch. 15; hyrumslaw.com; semver.org; addyosmani/agent-skills `deprecation-and-migration`; backnotprop/pstack `principle-migrate-callers-then-delete-legacy-apis`

## Steps

### 1. Decide whether to deprecate

State why: replacement exists, maintenance or security cost, design flaw. Estimate the cost of migration vs keeping it. Decide advisory (encouraged) or compulsory (with a deadline).

### 2. Find every caller

Search the codebase and usage telemetry (logs, metrics, package download stats) for all callers, including indirect and behavioral dependencies (Hyrum's Law). Use `apply-change-impact-analysis`.

### 3. Provide the replacement and migration path

The replacement must cover callers' real use cases. Write a migration guide with before/after examples; provide codemods or automated rewrites where possible.

### 4. Announce

Mark the API deprecated in code (annotations, compiler/lint warnings), docs and changelog (`write-release-note`); state the replacement and timeline. For public APIs, follow semver: deprecate in a minor release, remove in a major.

### 5. Migrate callers

For internal code, the team deprecating the API migrates callers — in the same wave as introducing the replacement where feasible — rather than leaving it to every other team. Use incremental techniques when needed (`apply-parallel-change`, `apply-branch-by-abstraction`, `apply-strangler-fig-pattern`). Track remaining callers.

### 6. Delete

When callers reach zero (or the deadline passes for external ones), delete the old API, its tests and docs. Don't keep compatibility shims "just in case."

## Rules

- Never deprecate without a working replacement and migration path.
- Know every caller before setting a removal date.
- Internal callers are migrated by the deprecating team.
- Warn in code, docs and changelog.
- Track remaining usage to zero.
- Delete the old API once usage is gone.

## Examples

**Internal date-formatting helper replaced by a standard library function:** 214 call sites found by search. A codemod rewrites 200; the remaining 14 need manual changes for edge cases the old helper handled (rounding behavior). The old helper is marked deprecated with a lint rule, the 14 are migrated within the sprint, and the helper is deleted in the same release.

## Common Mistakes

- **Eternal deprecation:** two APIs maintained for years.
- **Removing without data:** surprised callers break in production.
- **Replacement missing features:** callers can't move.
- **Leaving migration to everyone else:** it never happens.
- **Compatibility layers kept forever:** the old API in disguise.

## When NOT to Use

- APIs with no callers — just delete.
- Replacing an entire system — use `apply-strangler-fig-pattern` for the incremental cut-over.
- Versioning a public API intentionally kept in parallel — use `design-api-versioning-strategy`.
