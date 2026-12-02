---
name: design-library-project-structure
description: Use when creating a reusable library, SDK, or package to publish (npm, PyPI, crates.io, Maven Central, Go modules, NuGet), or when an existing one leaks internals, breaks consumers on minor releases, ships tests or dev files, or has an unclear public API.
source: 'Python Packaging Authority, "Packaging Python Projects" and "src layout vs flat layout"; Node.js Documentation, "Packages — exports field"; The Cargo Book, "Package Layout"; Go Team, "Organizing a Go module", 2023; Preston-Werner, "Semantic Versioning 2.0.0"; Bloch, "How to Design a Good API and Why it Matters", OOPSLA 2006 companion'
tags: [project-structure, library-design, packaging, public-api, semver, developer]
related: [design-repository-layout, apply-hyrums-law, apply-changesets, write-changelog, design-monorepo-structure]
---

# Design Library Project Structure

Structure a library so the **public API is small, explicit, and separate from internals**, the published artifact contains only what consumers need, and releases follow semantic versioning with a changelog.

## Why This Is Best Practice

**Adopted by:**
- The official packaging guides of every major ecosystem: PyPA (src layout), Node.js (`exports`), the Cargo Book, the Go module layout guide, and Maven's standard layout.
- Semantic Versioning is the de-facto versioning contract for npm, Cargo, and Go modules.

**Impact:**
- Hyrum's Law: with enough users, every observable behavior becomes depended upon. Unhidden internals become de-facto API that you can never change (see `apply-hyrums-law`).
- An explicit `exports` map and a src layout prevent consumers and tests from importing internals or the uninstalled source tree.

**Why best:**
- Public APIs are forever, and internals change constantly (Bloch, 2006).
- A structure that makes the public surface explicit, hides everything else, and publishes a minimal artifact lets you refactor freely without breaking users.

Sources: PyPA Packaging User Guide. Node.js docs, "Package entry points" (`exports`). The Cargo Book, "Package Layout". Go Team (2023), "Organizing a Go module". Preston-Werner, T., "Semantic Versioning 2.0.0" (semver.org). Bloch, J. (2006), "How to Design a Good API and Why it Matters".

## Steps

1. **Use the ecosystem's canonical layout:**
   - **Python:** `src/<pkg>/` with `__init__.py` defining the public API (`__all__`). Private modules are prefixed `_`. `tests/` outside `src`. `pyproject.toml`. Ship a `py.typed` marker if typed.
   - **TypeScript/JS:** `src/` compiled to `dist/`. `package.json` with an `exports` map (ESM, plus CJS if needed), `types`, and `files: ["dist"]`. One public `src/index.ts`, with internals under `src/internal/`.
   - **Rust:** `src/lib.rs` re-exports the public items. Modules are private by default, `pub(crate)` for internals. `examples/`, `tests/` (integration), and `benches/`.
   - **Go:** the module root is the main package API. Put private code under `internal/` (compiler-enforced). Add a `/v2` path for major versions.
   - **Java/Kotlin:** `src/main` and `src/test`, a public API package plus `internal` packages hidden via JPMS `module-info` or documented as unsupported.

2. **Make the public API explicit and minimal.** One entry point re-exports what users may use. Everything else is private by visibility rules, not just by convention. Start small, because adding API later is easy and removing it is a breaking change.

3. **Separate published content from development content.** Ship only built code, type definitions, the license, and the README. Use `files`/`.npmignore`, `[tool.setuptools.packages.find]`, or Cargo `include`. Check with `npm pack --dry-run`, `python -m build && twine check`, or `cargo package --list`.

4. **Minimize and scope dependencies.** Keep runtime dependencies few. Use `peerDependencies` for frameworks the host app provides (React). Put dev tools in dev dependencies. Use wide-but-safe version ranges for libraries, and never commit pinned lockfiles *as constraints* for consumers.

5. **Document from the structure.**
   - A README with install instructions and a minimal example.
   - API docs generated from docstrings or comments (Sphinx/mkdocstrings, TypeDoc, rustdoc, godoc).
   - Runnable `examples/` tested in CI.

6. **Test the public API like a consumer.** Tests import the installed package (the src layout enforces this). Add type tests (tsd, mypy on examples) and an API-surface check (api-extractor, cargo-semver-checks, griffe, `apidiff` for Go) to catch accidental breaking changes.

7. **Version with SemVer and keep a changelog.** Breaking changes mean a major bump. Use Changesets, release-please, or cargo-release (see `apply-changesets` and `write-changelog`). Deprecate first, emitting warnings for at least one minor release, before removing.

8. **Support a defined matrix.** Declare supported runtime versions (`requires-python`, `engines`, `rust-version`, the `go` directive) and test them all in CI.

## Rules

- Only what's exported from the entry point is public. Everything else is hidden by the language's visibility rules.
- The published artifact contains no tests, fixtures, or source maps unless intended.
- Breaking the public API means a major version bump, after a deprecation period.
- Frameworks the consumer already has are peer dependencies.
- Examples and docs are tested in CI.

## Common Mistakes

- **Deep imports used by consumers** (`mylib/dist/utils/helpers`). These become API you can't change. Lock them down with `exports`.
- **Flat Python layout** where tests pass against the local source tree but the built wheel is broken. Use src layout.
- **Publishing the whole repo.** Large packages that leak `.env.example`, tests, and fixtures.
- **Unbounded or pinned dependency versions** in a library. Either breaks consumers. Use compatible ranges.
- **Silent breaking changes in minor releases.** Use API-diff tooling in CI.

## Examples

**TypeScript SDK:**
- `src/index.ts` exports `createClient` and the types, and `src/internal/http.ts` stays private.
- `package.json` sets `"exports": { ".": { "import": "./dist/index.js", "require": "./dist/index.cjs", "types": "./dist/index.d.ts" } }` and `"files": ["dist"]`.
- `api-extractor` fails CI on unintended API changes, and Changesets publishes.

**Python library:** `src/geokit/__init__.py` exposes `distance` and `Point`. Helpers live in `src/geokit/_math.py`. `tests/` runs against the installed package via `uv run pytest`, and CI checks Python 3.10–3.13.

## When NOT to Use

- **Internal code that is only ever consumed within one monorepo**, where a lighter workspace package without publishing ceremony is enough (see `design-monorepo-structure`).
- **Applications and services.** See `design-backend-project-structure` and `design-frontend-project-structure`.
