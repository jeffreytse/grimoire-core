---
name: optimize-skill-trigger-description
description: Use when an agent skill, plugin command, subagent, or tool exists but the agent doesn't invoke it when it should (undertriggering), invokes it for near-miss requests where another skill fits (overtriggering), or you are about to ship a new skill and have never measured how reliably its description triggers.
source: Anthropic, Agent Skills documentation and best practices (docs.claude.com); Anthropic Engineering, "Equipping agents for the real world with Agent Skills" (2025); Agent Skills open specification (agentskills.io); Hastie, Tibshirani & Friedman, "The Elements of Statistical Learning" (2nd ed., 2009) — held-out evaluation to avoid overfitting; anthropics/skills skill-creator (Apache-2.0)
tags: [agent-skills, skill-description, triggering, llm-evals, prompt-optimization, ai-agents, overfitting]
related: [write-agent-instructions, write-best-practice-skill, review-best-practice-skill, apply-evaluation-driven-development, write-eval-suite, run-agent-skill-eval-loop]
---

# Optimize Skill Trigger Description

Treat a skill's description as a classifier: build a labeled set of realistic should-trigger and near-miss should-not-trigger requests, measure trigger rates over repeated runs, revise the description, and pick the winner on a held-out split.

## Why This Is Best Practice

**Adopted by:** In Agent Skills (Claude, and the open agentskills.io format adopted by other agents), only the name and description are always in context; the body loads only if the model decides the description matches. Anthropic's skill-creator ships a description-optimization loop built on exactly this labeled-query method, and its docs note models tend to undertrigger skills.
**Impact:** A skill that never loads delivers nothing, however good its body. A skill that loads on near-misses wastes context and displaces the right skill. Both failures are invisible without measurement because nothing errors.
**Why best:** Hand-tweaking a description against one or two prompts overfits; keyword-stuffing raises false triggers. A labeled set with repeated runs and a train/test split gives a real estimate and protects against tuning to the examples.

Sources: Anthropic Agent Skills docs; Anthropic Engineering (2025); agentskills.io; Hastie et al. (2009); anthropics/skills skill-creator

## Steps

### 1. Write about 20 realistic queries

Make them what users actually type — concrete, with file names, column names, company context, typos, casual phrasing, varied lengths.

- **8–10 should-trigger:** different phrasings of the same intent, cases where the user never names the skill or file type, uncommon uses, and cases where this skill competes with another and should win.
- **8–10 should-not-trigger near-misses:** share keywords or domain with the skill but need something else (adjacent domain, different tool more appropriate). "Write a fibonacci function" is useless as a negative for a PDF skill.

Make queries substantive: agents rarely consult skills for one-step tasks they can do directly, so trivial queries won't trigger regardless of description.

### 2. Review the set with the skill owner

Bad labels produce bad descriptions. Confirm each label and remove ambiguous ones.

### 3. Split and baseline

Hold out ~40% as a test set. Run each query several times (e.g. 3) with the current description in the real agent and model, recording trigger rate per query.

### 4. Revise the description

Put all "when to use" information in the description, not the body. Lead with triggering situations and symptoms, name the contexts where users won't use the skill's vocabulary, and add explicit exclusions for the near-miss cases that fired. A slightly "pushy" phrasing ("use whenever…, even if they don't say X") counters undertriggering.

### 5. Iterate on train, select on test

Re-measure each candidate on both splits; iterate a few rounds on train failures. Choose the description with the best **test** score, not train.

### 6. Apply and record

Update the frontmatter, show before/after with scores, and keep the query set to re-run when the skill or neighboring skills change.

## Rules

- Description = triggering conditions; body = method.
- Negatives must be near-misses.
- Measure trigger rates over repeated runs, on the model users actually run.
- Select on held-out queries.
- Re-test when adding skills that overlap.

## Examples

**Spreadsheet skill:** Should-trigger: "my boss sent 'Q4 sales final FINAL v2.xlsx' — add a margin % column, revenue's in C, costs in D i think." Near-miss negative: "write a pandas script that loads our Postgres orders table and emails a weekly CSV" (tabular, but the deliverable is a script). Initial description fired on the negative; adding "Do not use when the deliverable is a script or pipeline rather than a spreadsheet file" fixed it.

**Undertriggering:** A changelog skill never fired on "draft notes for v2.3 from these merged PRs." Adding "release notes" and "from merged PRs or commits" to the trigger conditions raised the hit rate on held-out phrasings.

## Common Mistakes

- **Summarizing the workflow** in the description instead of the trigger conditions.
- **Obvious negatives** that test nothing.
- **Single runs** — triggering is stochastic.
- **Choosing by train score**, overfitting to the examples.
- **Trivial test queries** that would never trigger any skill.

## When NOT to Use

- The skill body produces poor output once loaded — use `run-agent-skill-eval-loop`.
- Writing always-loaded instructions (AGENTS.md, CLAUDE.md) — use `write-agent-instructions`.
- Grimoire-core skill quality review — use `review-best-practice-skill`.
