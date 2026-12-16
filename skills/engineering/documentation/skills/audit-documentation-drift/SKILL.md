---
name: audit-documentation-drift
description: Use when docs, READMEs, module docs, ADRs, or agent instruction files may be stale — the code has changed since they were written, readers (or AI agents) follow outdated instructions, or you need to know which docs are still accurate and prevent them from silently going out of date again.
source: addyosmani/agent-skills documentation-and-adrs, "Documentation Drift" (MIT); Write the Docs, "Docs as Code" guide; Google, "Software Engineering at Google" (2020), ch. 10 Documentation — freshness and ownership; Keep a Changelog 1.1.0
tags: [documentation, docs-as-code, staleness, version-control, technical-writing, maintenance]
related: [write-adr, write-readme, write-api-documentation, write-changelog, write-agent-instructions]
---

# Audit Documentation Drift

Decide whether each doc is current from version-control history — did its code change after the doc did? — rather than from how confident it sounds; report uncertain cases as "can't tell," fix stale docs with an appended change note, and add ownership and CI checks so drift is caught automatically.

## Why This Is Best Practice

**Adopted by:** The docs-as-code movement (Write the Docs) keeps documentation in the repo, reviewed alongside code; Google assigns doc owners and freshness dates and treats docs like code. Osmani's agent-skills adds a git-history test, since agents read docs as authoritative.
**Impact:** Stale docs are worse than none: they mislead new engineers and AI agents with confident wrong instructions. A mechanical comparison of last-change commits finds candidates fast and avoids trusting confident-sounding prose.
**Why best:** The alternatives — periodic manual reviews, or trusting the doc's own "last updated" note — miss drift between reviews. History-based checks plus co-change rules in review catch drift at the source.

Sources: addyosmani/agent-skills; Write the Docs, "Docs as Code"; Winters, Manshreck & Wright, *Software Engineering at Google* (2020); keepachangelog.com

## Steps

### 1. Map each doc to the code it describes

`docs/rate-limiter.md` → `src/rate-limiter.js`; README "Commands" → `package.json` scripts / Makefile.

### 2. Compare last-change commits

```bash
code=$(git log -1 --format=%H -- src/rate-limiter.js)
doc=$(git log -1 --format=%H -- docs/rate-limiter.md)
if [ "$code" = "$doc" ]; then echo current
elif git merge-base --is-ancestor "$doc" "$code"; then echo stale
elif git merge-base --is-ancestor "$code" "$doc"; then echo current
else echo "can't tell"; fi
```

### 3. Treat unordered history as "can't tell"

Divergent branches, rebases, or shallow clones (boundary commits) make ordering unknowable — say so; never report current.

### 4. Verify stale candidates against the code

Run documented commands; compare documented APIs, flags, and defaults with the source.

### 5. Fix and record

Update the doc in the same PR as the code where possible; for docs with change logs, append a dated entry with the reason — never rewrite earlier entries.

### 6. Prevent recurrence

CODEOWNERS for docs, a PR checklist item ("docs updated?"), CI that runs documented commands or flags code changes without doc changes in mapped pairs.

## Rules

- Decide freshness from history, not tone.
- Unknown ordering is "can't tell."
- Verify by running, not reading.
- Append to change logs; never rewrite.
- Every important doc has an owner.

## Examples

**Agent following old setup docs:** An agent kept running `npm run seed`, removed months ago. The audit mapped 14 docs; 5 stale (code changed after doc), 2 can't tell (rebased branch). README fixed and CI now runs README commands in a container; CLAUDE.md gained an owner.

## Common Mistakes

- **Trusting "last updated" headers.**
- **Calling ambiguous history current.**
- **Rewriting change logs** and losing the reasons.
- **Fixing docs without fixing the process.**
- **Ignoring agent instruction files** as docs.

## When NOT to Use

- Writing a new decision record — use `write-adr`.
- Writing a README from scratch — use `write-readme`.
- Generated API reference that is rebuilt from code automatically.
