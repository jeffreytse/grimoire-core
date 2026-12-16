---
name: build-research-repository
description: Use when user research keeps getting repeated because nobody can find past findings, insights live in scattered slide decks and project folders, new team members cannot learn what is already known, or stakeholders cite research without being able to trace it back to evidence.
source: Tomer Sharon, "Polaris" research repository at WeWork and "atomic research nuggets" (2016–2018); Daniel Pidcock, "Atomic Research" (2018); ResearchOps Community, "ResearchOps Framework" (2018); Nielsen Norman Group, "Research Repositories for Tracking UX Research and Growing Your ResearchOps" (2020); owl-listener/designer-skills research-repository (MIT)
tags: [research-repository, research-ops, atomic-research, insight-management, ux-researcher, knowledge-reuse, tagging-taxonomy]
related: [write-research-synthesis, design-research-plan, apply-user-needs-triangulation, apply-insight-synthesis, design-documentation-structure]
---

# Build Research Repository

Set up a repository where discrete, evidence-linked insights — not reports — are the unit of storage, tagged with a controlled vocabulary and maintained by a routine, so research compounds across studies and teams.

## Why This Is Best Practice

**Adopted by:** Atomic research (observations → insights → recommendations, each linked) was popularized by Tomer Sharon's Polaris at WeWork and Daniel Pidcock; repositories are a core pillar of the ResearchOps Community framework and NN/g guidance.
**Impact:** Findable insights prevent re-running studies that already exist, let teams build on prior evidence, and make research citations verifiable.
**Why best:** Report-based archives bury the reusable finding inside a long deck. Storing atomic insights with links to their evidence makes each finding searchable, comparable across studies, and honest about confidence.

Sources: Sharon, Polaris (2016–2018); Pidcock, "Atomic Research" (2018); ResearchOps Community (2018); NN/g (2020)

## Steps

### 1. Define the layers

- **Evidence** — raw data: transcripts, recordings, survey exports, session notes
- **Observations / nuggets** — a single fact from evidence ("P4 searched for 'invoice' in settings")
- **Insights** — a conclusion supported by several observations, ideally across studies
- **Studies** — the context: method, date, sample, researcher

Make insights the primary search entry point; everything links down to evidence.

### 2. Specify the insight record

Statement (one specific sentence), confidence (high / medium / low, with the reason), method, date, sample and segment, tags, links to study and evidence, related or conflicting insights, status (current / superseded / disputed).

### 3. Design the taxonomy before loading content

Controlled vocabulary across a few dimensions: product area, topic, user segment, journey stage, sentiment. Keep each dimension short and documented with definitions; cap tags per insight to prevent tag inflation. One owner approves new tags.

### 4. Seed it with recent, high-value research

Migrate the last 6–12 months of studies most likely to be reused, not the whole archive. An empty or half-migrated repository loses trust fast.

### 5. Build the contribution routine

Adding insights is part of finishing a study (definition of done), not a separate chore. Provide a template; review new entries for tag consistency.

### 6. Drive usage

Link insights in PRDs and design reviews; run a "what do we already know?" search at every project kickoff; publish a periodic digest of new insights.

### 7. Maintain

Quarterly: reconcile tags, mark superseded insights, review low-confidence insights for validation, archive stale ones with a reason.

## Rules

- The atomic insight, not the report, is the unit of storage.
- Every insight links to its evidence and study.
- Confidence and date are mandatory — old or single-session findings must look different from validated ones.
- The taxonomy is defined and owned before anyone tags.
- Contribution is part of finishing every study.
- Consent and privacy terms govern what raw data is stored and who can see it.

## Examples

**Kickoff search:** A team planning a billing redesign searched "billing" + "small business" and found seven insights across three past studies, two high-confidence — they skipped a discovery round and ran a targeted usability test instead.

**Superseded insight:** "Users don't trust auto-categorization" (2022, low confidence) was marked superseded by a 2024 multi-study insight showing trust after an undo affordance shipped.

## Common Mistakes

- **Dumping reports** into a shared drive and calling it a repository.
- **Free-form tags** — search fails within months.
- **No owner** — contribution stops after launch.
- **Mixing observations and conclusions** — readers can't judge strength.
- **Storing personal data** beyond what participants consented to.

## When NOT to Use

- Synthesizing a single study's findings — use `write-research-synthesis`.
- Planning a new study — use `design-research-plan`.
- A tiny team with one researcher and a handful of studies a year — a simple tagged spreadsheet may be enough.
