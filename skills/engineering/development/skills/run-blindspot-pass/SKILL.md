---
name: run-blindspot-pass
description: Use when you or someone you're helping is about to work in unfamiliar territory — a new area of the codebase, an unfamiliar domain like video, payments, or infrastructure — and the risk is not the questions they know to ask but the ones they don't know exist.
source: Donald Rumsfeld / Luft & Ingham, Johari window — known and unknown unknowns; Gary Klein, "Sources of Power" (1998) — expert cue recognition; Thariq Shihipar, Anthropic essays on clarifying unknowns for coding agents (claude.com blog); Neeeophytee/finding-unknowns-skills blindspot-pass (MIT)
tags: [unknown-unknowns, onboarding, risk-discovery, ai-coding-agents, requirements, codebase-exploration]
related: [apply-assumption-surfacing, run-intent-discovery-interview, apply-premortem, run-design-rationale-recovery]
---

# Run Blindspot Pass

Before starting work in unfamiliar territory, explore it first and report the landmines, hidden constraints, examples of good work, and the questions an expert would ask — ending with a rewritten request — so the real task starts from a better map.

## Why This Is Best Practice

**Adopted by:** The Johari window's "unknown unknowns" quadrant names the problem; Klein's research on expertise shows experts differ from novices mainly in recognizing cues novices don't see. Anthropic's Claude Code team describes a pre-task exploration pass as a cheap way to move unknowns into view before implementation makes them expensive.
**Impact:** A newcomer's prompt encodes only what they know to ask. Deprecated paths, half-migrated patterns, invariants that must hold, and domain table stakes are discovered mid-implementation — or in production.
**Why best:** Asking clarifying questions only surfaces known unknowns. Exploring the territory and reporting what an expert would notice is the only reliable way to surface what the requester couldn't have asked about.

Sources: Luft & Ingham, Johari window (1955); Klein, *Sources of Power* (1998); Shihipar, Anthropic blog; Neeeophytee/finding-unknowns-skills

## Steps

### 1. Establish goal and experience level

Ask, or infer: what are they trying to do, and how familiar are they with this specific area? A senior engineer new to the payments module needs different warnings than a newcomer to software.

### 2. Explore before reporting

Read the relevant module, its history, its tests, conventions, and prior examples in the repo. For an external domain, check what practitioners treat as table stakes (official docs, standards).

### 3. Report in four sections

- **Landmines** — mistakes newcomers here typically make; repo-specific potholes (deprecated paths, misleading names, half-finished migrations).
- **Hidden context** — decisions already made that constrain the work; invariants that must hold.
- **What good looks like** — 2–3 concrete examples of the pattern done well, here or elsewhere.
- **Questions you should be asking** — 3–5 expert questions, each with your best-guess answer.

### 4. Rewrite their request

End with their original request rewritten to include what you found, so the gap between their map and the territory is visible.

### 5. Stop

Don't start implementing. The deliverable is understanding.

## Rules

- Prioritize unknowns that would change the approach or architecture over trivia.
- Every landmine is specific to this code or domain, not generic advice.
- Best-guess answers are labeled as guesses.
- "No significant blindspots here" is a valid, valuable result — say it plainly.
- Keep it to one screen.

## Examples

**New to video:** "Add video upload to the app." Landmines: browser-recorded files are often variable-frame-rate; iOS HEVC won't play in some browsers; transcoding must be async. Hidden context: the storage bucket has a 5 GB object policy. Expert question: "Do we need adaptive bitrate streaming, or is progressive download fine?" (guess: progressive, given short clips). Rewritten request: "Add async upload of clips under 2 minutes, transcode to H.264 MP4, progressive playback, reject files over the storage policy limit."

**Simpler than feared:** The "scary" billing module turns out to be a thin wrapper over the provider SDK with good tests — reported as low risk, one landmine (webhook retries are not deduplicated).

## Common Mistakes

- **Starting the task** — the pass turns into implementation and the report never arrives.
- **Generic checklists** — "consider security and performance" adds nothing.
- **Trivia over structure** — listing naming quirks while missing an invariant.
- **Inventing problems** — padding the report when the area is genuinely simple.
- **No rewritten request** — the findings never feed back into the work.

## When NOT to Use

- Familiar territory where the requester is the expert.
- The request is ambiguous rather than unfamiliar — use `apply-assumption-surfacing`.
- You need the requester's goals and constraints, not the territory's — use `run-intent-discovery-interview`.
