---
name: design-llm-judge-evaluator
description: Use when an LLM is (or will be) grading other LLM outputs — scoring answers, picking the better of two responses, gating an agent's work, or ranking prompt/model variants — and its scores are inconsistent across runs, flip when answer order changes, favor long or confident answers, or nobody has checked them against human judgment.
source: Lianmin Zheng et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (NeurIPS 2023); Peiyi Wang et al., "Large Language Models are not Fair Evaluators" (2023); Yang Liu et al., "G-Eval — NLG Evaluation using GPT-4 with Better Human Alignment" (EMNLP 2023); Pat Verga et al., "Replacing Judges with Juries" (2024); Yilun Du et al., "Improving Factuality and Reasoning in Language Models through Multiagent Debate" (2023); Eugene Yan, "Evaluating the Effectiveness of LLM-Evaluators" (2024); muratcankoylan/Agent-Skills-for-Context-Engineering advanced-evaluation (MIT); NeoLabHQ/context-engineering-kit judge, judge-with-debate, critique (GPL-3.0)
tags: [llm-as-judge, llm-evaluation, rubric-design, evaluator-bias, pairwise-comparison, ai-engineer, eval-reliability]
related: [write-eval-suite, plan-preregistered-model-eval, apply-evaluation-driven-development, run-agent-skill-eval-loop, audit-llm-output]
---

# Design an LLM Judge Evaluator

Build an LLM-as-judge that scores one criterion at a time against a written rubric, cites evidence before scoring, neutralizes known biases (position, length, self-preference, authority), and is validated against human labels before anyone trusts its numbers.

## Why This Is Best Practice

**Adopted by:** LLM-as-judge is the standard way to grade open-ended output at scale — MT-Bench and Chatbot Arena (LMSYS), OpenAI Evals model-graded templates, Anthropic's eval guidance, and most LLM observability tools (LangSmith, Braintrust, Arize Phoenix) ship judge templates. The bias findings and mitigations below come from the papers that established the method.
**Impact:** Zheng et al. found strong judges agree with humans about as often as humans agree with each other — but only after controlling for position, verbosity, and self-enhancement bias. Wang et al. showed that simply swapping answer order can reverse a judge's verdict. An unvalidated judge produces confident numbers that silently reward the wrong thing.
**Why best:** Exact-match metrics can't grade open-ended output and human grading doesn't scale. A rubric-driven, bias-controlled, human-calibrated judge is the only option that is both scalable and trustworthy; anything less is a random-number generator with good prose.

Sources: Zheng et al. (2023); Wang et al. (2023); Liu et al., G-Eval (2023); Verga et al. (2024); Du et al. (2023); Yan (2024)

## Steps

### 1. Prefer code; use a judge only for what code can't check

Run deterministic checks first (schema, tests, regex, required citations present). Send only the residual, genuinely subjective criteria to a judge.

### 2. Choose the protocol per criterion

| Criterion type | Protocol |
|----------------|----------|
| Objective, has a reference answer (factual accuracy, instruction compliance) | Direct scoring against the reference |
| Subjective preference (tone, helpfulness, style) | Pairwise comparison |
| Gate decision (ship / retry) | Binary pass/fail with stated threshold |

### 3. Write the rubric before judging

One criterion per judge call — never "rate overall quality". For each criterion give: definition, score levels with observable characteristics (1–3 or 1–5; use 1–10 only with per-level descriptions), one example per level if possible, and explicit edge-case rules. Generate the rubric in a separate step (a "meta-judge") from the task spec, not from the candidate outputs, so it can't be fitted to what was produced.

### 4. Make the judge cite evidence before the score

Prompt order: rubric → candidate → "quote the parts of the response that bear on this criterion" → reasoning → score as structured output (JSON with `evidence`, `reasoning`, `score`). Scores without evidence can't be audited.

### 5. Neutralize known biases

- **Position:** for pairwise, run both orders (A,B) and (B,A); if verdicts disagree, record a tie / low confidence.
- **Length/verbosity:** instruct the judge that length is not quality; test with padded variants of the same answer.
- **Self-preference:** use a judge from a different model family than the generator.
- **Authority/confidence:** require claims to be checked against provided sources, not tone.
- **Blinding:** label candidates A/B, never by model or variant name.

### 6. Calibrate against humans

Hand-label a sample (start with ~50–100 items covering easy, hard, and edge cases). Measure agreement with the right metric — precision/recall or Cohen's kappa for pass/fail, Spearman/Kendall for ordinal scores, position-consistency rate for pairwise. Inspect *systematic* disagreements by criterion; revise the rubric, not just the prompt wording.

### 7. Scale and escalate deliberately

For high-stakes calls, use a panel of judges from different families and aggregate (PoLL) or a structured debate where judges critique each other's verdicts for a bounded number of rounds. For volume, screen with a cheap judge and escalate low-confidence or disagreeing cases to a stronger judge or a human.

### 8. Version and monitor the judge

Version-control the rubric and judge prompt; rerun the calibration set on every change. Re-anchor periodically — rubrics drift as model outputs improve.

## Rules

- One criterion per judge call; report per-criterion scores, not only an aggregate.
- Evidence before score, always.
- Pairwise judging always runs both orders.
- Judge model family differs from the generator's.
- No judge goes into a gate or dashboard until it has measured agreement with human labels.
- Rubric and judge prompt are versioned; a changed judge invalidates old comparisons.

## Examples

**Support-reply grader:** A single "rate 1–10" judge gave nearly every reply 7–8. Split into three binary criteria (resolves the question, cites the correct policy, no promises outside policy), each with evidence quotes. Against 80 hand-labelled replies, the "cites policy" criterion had low kappa; its rubric lacked an edge rule for paraphrased policies. Adding one rule raised agreement to an acceptable level and the judge went into CI.

**Prompt A/B:** Pairwise judge preferred variant B 70% of the time — but only when B was shown first. With order swapping, the result was a tie; the "improvement" was position bias.

## Common Mistakes

- **Holistic "overall quality" scores** that mix several criteria and can't be debugged.
- **Single-order pairwise comparison.**
- **Same model generates and judges.**
- **Never checking the judge against humans** — trusting it because its reasoning reads well.
- **Rubric written after seeing outputs,** fitted to the current candidates.
- **Wide scales without level descriptions** (1–10 with no anchors).

## When NOT to Use

- The criterion is checkable by code (tests, schema, exact match) — use the deterministic check (`apply-deterministic-verifier-chain`).
- Designing the whole eval suite, datasets, and CI gates — use `write-eval-suite`; this skill covers the judge component.
- Fixing the decision, arms, and stop rules of an expensive comparison — use `plan-preregistered-model-eval`.
