---
name: plan-open-source-release
description: Use when a private repository is about to be made public, or an internal project is being released as open source — before flipping visibility — and history may contain secrets or confidential data, and the project lacks a license, security policy, working build instructions, CI, or release process.
source: GitHub Docs, "Setting up your project for healthy contributions," secret scanning and push protection; TODO Group / Linux Foundation, "Open Source Guides for the Enterprise" — starting an open source project; OpenSSF Scorecard checks (securityscorecards.dev); opensource.guide, "Starting an Open Source Project"; trailofbits/skills open-sourcing (CC-BY-SA-4.0)
tags: [open-source, release-readiness, secret-scanning, licensing, security-policy, repository-hygiene]
related: [review-open-source-license, review-secrets-management, design-supply-chain-security, design-cicd-pipeline-security, write-changelog]
---

# Plan Open Source Release

Audit the full history for secrets and confidential data first, then make the repository understandable, licensed, buildable, tested, protected, and releasable — and verify it by following your own README in a clean checkout.

## Why This Is Best Practice

**Adopted by:** Corporate open-source program offices (OSPOs) following TODO Group guidance run a release checklist covering legal, security, and community readiness; GitHub recommends community health files and enables secret scanning and push protection for public repositories; OpenSSF Scorecard measures branch protection, CI, dependency updates, and security policy.
**Impact:** Once public, history is cloned and indexed within minutes; leaked credentials and client data cannot be recalled. Projects without license, docs, or a security contact deter adoption and leave reporters with no safe disclosure channel.
**Why best:** Doing secrets first prevents irreversible exposure; doing the rest before launch avoids a public first impression of a broken build and an unlicensed codebase.

Sources: GitHub Docs (community health files, secret scanning); TODO Group Open Source Guides; OpenSSF Scorecard; opensource.guide; trailofbits/skills open-sourcing

## Steps

### 1. Audit secrets and confidential data — before anything else

- Ask whether the project ever handled credentials, customer data, or client-confidential material.
- Scan the full git history (all branches and tags) with a secret scanner, not just the working tree.
- Check beyond git: CI logs and artifacts, issues, PR comments, wikis, release assets, test fixtures derived from real data.
- If secrets are found: rotate them (revocation alone is not enough — the material still reveals infrastructure), and prefer publishing a fresh repository with squashed history over rewriting history that forks may already have.

### 2. Document the project

README with what it is, how to install, a copy-pasteable usage example, how to contribute, and the license. Add `SECURITY.md` with a reporting channel, `CONTRIBUTING.md`, and a code of conduct if you expect outside contributors.

### 3. License it

Follow the organization's policy; otherwise choose a well-known OSI license (e.g., Apache-2.0 or MIT for permissive, GPL/AGPL for copyleft). Add `LICENSE`, SPDX identifiers in package metadata, and confirm third-party code compatibility (`review-open-source-license`).

### 4. Tests and CI

Tests exist and pass; CI runs them on every PR across supported versions; lint and format checks enforced. Harden workflows (least-privilege tokens, pinned actions, no secrets on fork PRs) before they become public attack surface.

### 5. Repository settings

Branch protection on the default branch, required status checks and reviews, Dependabot or Renovate, secret scanning and push protection enabled, issue/PR templates.

### 6. Releases and versioning

Semantic version tags, CI-driven releases from tags, packages published under an organization-owned account, changelog.

### 7. Final review

Clone into a clean directory and follow the README from scratch. Re-scan for secrets. Only then switch visibility.

## Rules

- Secrets audit covers full history and non-git artifacts, and comes first.
- Leaked secrets are rotated, not just deleted.
- No public release without a license and a security contact.
- CI and workflows are hardened before going public.
- The README is verified in a clean checkout.

## Examples

**History leak caught:** Scanning history finds an AWS key removed in 2021. Key rotated; repository published fresh with a single squashed initial commit rather than rewriting history.

**Readiness gaps:** No `LICENSE`, CI only on `main`, README says `make install` but the Makefile was deleted. Fixed before launch; first external contributor's PR passes CI on day one.

## Common Mistakes

- **"The key was revoked, so history is fine."**
- **Scanning only the current tree.**
- **Rewriting history** and assuming forks and caches forget.
- **Publishing under a personal account** — bus factor and takeover risk.
- **Going public with untested build instructions.**

## When NOT to Use

- Routine development on an already-public project.
- Auditing third-party code for vulnerabilities — use a security review skill.
- Publishing a package from a repository that remains private — only the package-publishing steps apply.
