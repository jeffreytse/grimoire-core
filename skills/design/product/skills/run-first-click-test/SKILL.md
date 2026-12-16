---
name: run-first-click-test
description: Use when you need to know whether people can find where to start a task — a navigation, homepage, or dashboard redesign is in progress, analytics show users wandering before reaching a feature, or stakeholders argue about labels and placement — and you want evidence before building.
source: Bob Bailey and Cari Wolfson, "FirstClick Usability Testing" (usability.gov / Web Usability, 2009); Donna Spencer, "Card Sorting" (Rosenfeld, 2009) and tree testing practice; Jeff Sauro and James R. Lewis, "Quantifying the User Experience" (2nd ed., 2016); Nielsen Norman Group, "Tree Testing" and first-click guidance; owl-listener/designer-skills click-test-plan (MIT)
tags: [first-click-testing, findability, navigation, information-architecture, unmoderated-research, labeling, usability]
related: [run-card-sorting, design-information-architecture, run-usability-testing, design-navigation-patterns, design-research-plan]
---

# Run First-Click Test

Show participants a screen or prototype, give them a realistic task, record only where they click first and how long it takes, and use the pattern of first clicks to judge whether labels and placement lead people toward the right path.

## Why This Is Best Practice

**Adopted by:** First-click and tree testing are standard unmoderated methods in UX research practice (Nielsen Norman Group, usability.gov guidance) and are supported by mainstream research platforms. They sit alongside card sorting as the core findability toolkit.
**Impact:** Bailey and Wolfson's studies found that participants whose first click was on the correct path were far more likely to complete the task than those whose first click was wrong (roughly 87% versus 46% in their data). The first click is a strong early predictor of task success.
**Why best:** It is cheap, fast, works on a static image or wireframe, and isolates the labeling-and-placement question without the confounds of a full prototype. Large unmoderated samples give quantitative results in days.

Sources: Bailey & Wolfson (2009); Spencer (2009); Sauro & Lewis (2016); NN/g

## Steps

### 1. Write the research question

"Can people find where to update billing details from the account dashboard?" One question per task; tasks map to the decisions you need to make.

### 2. Write scenario tasks

Use the user's goal and words, never the interface's labels: "You were charged twice this month — where would you go to sort it out?" not "Click Billing." 5–10 tasks per participant; randomize order.

### 3. Define correct click areas

Before running, mark which regions count as success for each task (there may be more than one acceptable path). Agree this with stakeholders so results can't be reinterpreted afterward.

### 4. Pick stimulus and sample

Static screenshots or wireframes at the fidelity of the decision. For IA-only questions, use a tree test (text hierarchy, no visual design) instead. Aim for enough participants to see stable click distributions — unmoderated studies commonly use dozens per variant; recruit people who match the target users.

### 5. Run and collect

Record first-click location, time to first click, and a post-task confidence or difficulty rating (e.g. Single Ease Question). Add one optional "why did you click there?" for a subset.

### 6. Analyze

Per task: percent of first clicks in the correct region, heatmap of misclicks, median time to first click. Low success with fast clicks means a confident wrong label (a label actively misleading); low success with slow clicks means nothing looked right (missing or buried entry point). Report confidence intervals, not just percentages.

### 7. Act and retest

Change labels or placement for failing tasks, then rerun the same tasks on the revision to confirm the fix.

## Rules

- Task wording never contains the target label.
- Success regions are defined before data collection.
- One first click per task — don't let participants explore.
- Compare variants with identical tasks and comparable samples.
- Pair with qualitative follow-up for tasks that fail.

## Examples

**Mislabelled entry point:** 70% of participants seeking "change my delivery address" clicked "Account," but the feature lived under "Orders." Adding the action to Account (and a link from Orders) raised correct first clicks on retest.

**Two variants:** Homepage A uses "Solutions," B uses "Who we help." Correct first clicks for "find pricing for small teams" differ markedly; B also shows faster time to click. The team ships B's labeling.

## Common Mistakes

- **Leading tasks** that echo the menu label.
- **Deciding the "right" answer after seeing results.**
- **Treating first-click success as full task success** — it predicts, it doesn't guarantee.
- **Too few participants** to distinguish variants.
- **Testing visual polish** when the question is IA — use a tree test.

## When NOT to Use

- You need to see the whole task flow, recovery from errors, or reasons — run moderated `run-usability-testing`.
- You are generating the categories themselves — use `run-card-sorting`.
- The change can be measured live with traffic — use `design-experiment`.
