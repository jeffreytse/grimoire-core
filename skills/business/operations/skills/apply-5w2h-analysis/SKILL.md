---
name: apply-5w2h-analysis
description: Use when a problem, task, incident, or plan is described too loosely to act on — key facts are missing or assumed — and you need to question it systematically (who, what, where, when, why, how, how much) before analyzing causes or assigning work.
source: Toyota Production System and kaizen practice (5W1H); Masaaki Imai, "Kaizen" (1986); ASQ (American Society for Quality) quality tools; widely used in Lean, Six Sigma, and incident reporting
tags: [5w2h, problem-definition, questioning-technique, root-cause-analysis, action-planning, lean]
related: [apply-five-whys, apply-fishbone-diagram, apply-a3-problem-solving, apply-seven-step-problem-solving, apply-socratic-questioning]
---

# Apply 5W2H Analysis

Question a problem or plan across seven dimensions — what, why, who, where, when, how, how much — to expose missing facts and assumptions before analyzing or acting.

## Why This Is Best Practice

**Adopted by:** 5W1H questioning is part of the Toyota Production System and kaizen practice described by Imai, and 5W2H is a standard tool in Lean, Six Sigma and quality management training (ASQ), in A3 problem statements, and in incident and accident reporting formats. Journalism uses the same core questions as its standard for complete reporting.
**Impact:** Many problem-solving failures start with an incomplete problem statement — the team analyzes or fixes the wrong thing because the who, where or when was assumed. Asking the seven questions takes minutes and turns a vague report into a statement specific enough to analyze and measure.
**Why best:** The alternative — jumping from a vague description to causes or solutions — skips facts that often point straight to the cause (e.g., the problem happens only on one line, one shift, or since one date). 5W2H gives a complete, checklist-based sweep that anyone can apply without training.

Sources: Imai, "Kaizen: The Key to Japan's Competitive Success" (1986); Toyota Production System practice; ASQ quality tools resources

## Steps

### 1. State the subject

Write the problem, task or plan in one line: "Customer complaints about late deliveries increased."

### 2. Ask the seven questions

| Question | For a problem | For a plan |
|----------|---------------|-----------|
| What | What exactly happens? What is affected? | What will be done; what is the deliverable? |
| Why | Why does it matter? (Save cause analysis for step 4.) | Why is it needed; what goal does it serve? |
| Who | Who is affected, who reported it, who is involved? | Who is responsible; who else is involved? |
| Where | Where does it occur — site, line, region, channel? | Where will it be done? |
| When | When did it start; how often; any pattern? | When does it start and finish; milestones? |
| How | How does it happen; how was it detected? | How will it be done; method, steps? |
| How much | How many, how big, how costly? | What budget, resources, quantity? |

### 3. Answer with facts, and contrast with "is not"

Record evidence for each answer. For problems, add the contrast: where it occurs and where it doesn't, when it does and when it doesn't. Differences point to causes. Mark unknowns to investigate.

### 4. Write the refined statement

Combine answers into one specific statement: "Since 3 March, 18% of orders shipped from the Dallas warehouse arrived late (vs 4% elsewhere), mainly on weekend shifts, costing $40k in refunds per month."

### 5. Move to cause analysis or planning

For problems, take the refined statement into `apply-five-whys` or `apply-fishbone-diagram`. For plans, turn the answers into an action plan with owners and dates.

## Rules

- Answer with facts and data, not assumptions; mark unknowns.
- Ask all seven questions — skipping one is how key facts get missed.
- For problems, record where and when it does not occur as well.
- Keep "why" at step 2 to purpose and impact; do cause analysis separately.
- End with one refined, measurable statement.

## Examples

**IT incident:** Vague report: "The app is slow." 5W2H: What — checkout page loads in 8s; Who — mobile users; Where — Asia-Pacific region only; When — since Tuesday's release, peak hours; How — detected by customer complaints; How much — 12% drop in APAC mobile conversion. Refined statement points directly to the release's new image CDN configuration for APAC.

## Common Mistakes

- **Answering from assumptions:** "everyone knows it's the night shift."
- **Skipping "how much":** without scale, priority can't be set.
- **Confusing "why" with root cause:** jumping to blame before the facts are complete.
- **No contrast:** missing the "where it doesn't happen" clue.
- **Stopping at questions:** never writing the refined statement.

## When NOT to Use

- Problems already precisely defined with data — go straight to cause analysis.
- Deep cause analysis itself — use `apply-five-whys` or `apply-fishbone-diagram` after 5W2H.
- Strategic questions with many unknowns — use `apply-seven-step-problem-solving`.
