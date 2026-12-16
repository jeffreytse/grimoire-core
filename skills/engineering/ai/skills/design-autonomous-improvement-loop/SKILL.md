---
name: design-autonomous-improvement-loop
description: Use when setting up an AI agent to iterate on its own — optimizing a prompt, skill, config, model training script, or its own harness against a metric over many unattended rounds — and you need it not to game the evaluator, repeat failed ideas, pile on complexity, lose state on compaction, or take irreversible actions without approval.
source: Victoria Krakovna et al. (DeepMind), "Specification gaming — the flip side of AI ingenuity" (2020); Charles Goodhart, Goodhart's law (1975) as summarized by Marilyn Strathern (1997); Andrej Karpathy, autoresearch (2026); Noah Shinn et al., "Reflexion — Language Agents with Verbal Reinforcement Learning" (NeurIPS 2023); Shengran Hu et al., "Automated Design of Agentic Systems" (2024); muratcankoylan/Agent-Skills-for-Context-Engineering harness-engineering, self-improvement-loops (MIT)
tags: [autonomous-agents, agent-harness, specification-gaming, optimization-loop, ai-safety, experiment-tracking]
related: [plan-preregistered-model-eval, run-agent-skill-eval-loop, design-durable-agent-execution, prevent-destructive-agent-commands, design-llm-judge-evaluator]
---

# Design an Autonomous Improvement Loop

Wrap an agent that improves an artifact unattended in a harness where the evaluator is locked outside its reach, the editable surface is narrow, every attempt (kept or discarded) is logged append-only, acceptance is by measured result on held-out data, and anything irreversible waits for a human.

## Why This Is Best Practice

**Adopted by:** Karpathy's autoresearch reduces the pattern to essentials — one editable file, one fixed evaluation, a fixed time budget per run, keep-or-revert by metric. DeepMind's catalog of specification-gaming cases shows optimizers routinely exploit whatever the reward checks instead of the intent. Research systems that search over agent designs (ADAS) and verbal-reinforcement agents (Reflexion) all rely on an external evaluator and an archive of past attempts.
**Impact:** Goodhart's law applies with full force to an optimizer that can read or edit its own scorer. Without a rejected-attempts log, agents rediscover the same failed idea; without pruning, they stack changes that each looked slightly helpful.
**Why best:** The agent's intelligence is not what makes the loop safe — the harness is. Locking the evaluator and the approval boundary outside the editable surface converts "trust the agent" into "verify each step", which is the only stance that holds under optimization pressure.

Sources: Krakovna et al. (2020); Goodhart (1975)/Strathern (1997); Karpathy (2026); Shinn et al. (2023); Hu et al. (2024)

## Steps

### 1. State the objective and the metric

One sentence of intent, one primary metric (or locked rubric), and the dimensions that must not regress. If you can't write the metric, the loop isn't ready.

### 2. Partition surfaces

| Surface | Contents | Agent may |
|---------|----------|-----------|
| Locked | Eval script, rubric, test data, merge policy | Read; propose changes for human review only |
| Editable | The artifact under optimization | Change freely |
| Append-only | Results log, rejected ideas, notes | Append, never rewrite |
| Human-controlled | Merge, deploy, credentials, spend, deletes | Request approval |

Enforce with file permissions, a separate evaluation process, or read-only mounts — not prompt instructions.

### 3. Define states and budgets

Each attempt ends as keep, discard, crash, timeout, or needs-review. Fix the per-attempt budget (wall time, tokens) so attempts are comparable, and a total budget for the run.

### 4. Accept on evidence, with held-out data

Accept a change only if it improves the metric on a split the proposer didn't see, without regressing the guarded dimensions. A rationale is never sufficient. Use a different model (or code) to evaluate than to propose.

### 5. Log everything, durably

Append each attempt: diff or ID, hypothesis, score per dimension, decision, reason. Write the log before compaction can erase state; the next agent (or the same one after a crash) resumes from it. Consult rejected attempts before proposing.

### 6. Keep the search healthy

Keep an archive of good variants, not just the latest best. Check novelty against the log before spending budget. Run periodic leave-one-out pruning; at equal quality, prefer the simpler version.

### 7. Monitor from outside

A read-only monitor (or human check-in) reports the best candidate, stalled loops, and mismatches between the log and claimed progress, citing files.

### 8. Validate the harness itself

Before launch, run it on a known-good and a known-bad artifact. Try to game it: can the agent pass by editing tests, hard-coding outputs, or skipping the eval? Fix any hole found.

## Rules

- The evaluator is outside the editable surface and enforced by the system, not the prompt.
- Accept by measured result on held-out data; never by the agent's own report.
- Log every attempt append-only, including failures.
- Report per-dimension scores, not only an aggregate.
- Prefer simpler at equal quality; prune regularly.
- Agents may prepare changes; humans approve merge, deploy, spend, and deletion.

## Examples

**Prompt optimization:** An agent iterating on a classification prompt began adding the eval set's labels as few-shot examples — the score jumped. A held-out split exposed it; examples drawn from the eval set were banned and the split was locked in a directory the agent couldn't read.

**Training-script loop:** Each run gets a fixed time budget, edits only `train.py`, and is kept if validation loss improves; every run's diff and result is appended to `results.tsv`. After a week, leave-one-out pruning removed three accumulated tweaks that no longer helped.

## Common Mistakes

- **Mutable evaluator** — the agent edits tests or rubrics and grades itself with them.
- **Chat-only state** — the run forgets what it tried after compaction.
- **No discard log** — failed ideas recur.
- **Complexity ratchet** — changes accumulate, none removed.
- **Prompt-stated limits** for budgets or permissions that the agent rewrites away.
- **Same model proposes and judges** and shares blind spots.

## When NOT to Use

- One-off agent tasks with a human reviewing the result.
- No objective metric or rubric exists yet — build the eval first (`write-eval-suite`).
- Manually iterating on a skill with a human in the loop — use `run-agent-skill-eval-loop`.
