---
name: apply-llm-reasoning-technique
description: Use when an LLM gets multi-step problems wrong — math, logic, planning, puzzles, multi-hop questions, tasks needing lookups — and you're deciding whether to add step-by-step reasoning, sample several answers and vote, decompose into subproblems, search over alternatives, interleave tool calls, or offload computation to code, or when such a technique was added but cost rose without accuracy gains.
source: Jason Wei et al., "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (NeurIPS 2022); Takeshi Kojima et al., "Large Language Models are Zero-Shot Reasoners" (NeurIPS 2022); Xuezhi Wang et al., "Self-Consistency Improves Chain of Thought Reasoning in Language Models" (ICLR 2023); Denny Zhou et al., "Least-to-Most Prompting Enables Complex Reasoning in Large Language Models" (ICLR 2023); Shunyu Yao et al., "Tree of Thoughts" (NeurIPS 2023) and "ReAct" (ICLR 2023); Luyu Gao et al., "PAL — Program-aided Language Models" (ICML 2023); Zayne Sprague et al., "To CoT or not to CoT?" (2024); NeoLabHQ/context-engineering-kit thought-based-reasoning, tree-of-thoughts (GPL-3.0)
tags: [chain-of-thought, self-consistency, tree-of-thoughts, react, prompt-engineering, llm-reasoning, accuracy-improvement]
related: [design-prompt, design-parallel-agent-fan-out, apply-evaluation-driven-development, design-agent-tool-interface, apply-self-refine-loop]
---

# Apply an LLM Reasoning Technique

Pick the cheapest reasoning technique that matches the failure — step-by-step reasoning for multi-step logic, code for computation, tool interleaving for missing facts, decomposition for problems harder than the examples, voting for unstable answers, tree search for problems needing backtracking — and keep it only if an eval shows it pays for its tokens.

## Why This Is Best Practice

**Adopted by:** Each technique below comes from a widely replicated paper and is built into major frameworks and provider guidance: reasoning before answering (OpenAI and Anthropic prompting guides, and native "thinking" modes), ReAct-style tool loops (the basis of most agent frameworks), program-aided reasoning (code-interpreter tools), self-consistency sampling (common in evaluation and high-stakes answers).
**Impact:** Wei et al. showed large gains from chain-of-thought on arithmetic and symbolic benchmarks; Sprague et al.'s meta-analysis found the gains concentrate in math and symbolic reasoning, with little benefit on many other tasks. PAL showed offloading computation to an interpreter avoids arithmetic slips. ToT solved search-style puzzles that linear reasoning failed, at much higher cost.
**Why best:** Techniques differ in cost by orders of magnitude (one pass vs N samples vs a tree of calls). Matching technique to failure type avoids both under-thinking hard problems and paying many times over for tasks where step-by-step reasoning adds nothing.

Sources: Wei et al. (2022); Kojima et al. (2022); Wang et al. (2023); Zhou et al. (2023); Yao et al. (2023, two papers); Gao et al. (2023); Sprague et al. (2024)

## Steps

### 1. Diagnose the failure on real examples

Look at wrong answers: is it a logic slip in a multi-step chain, an arithmetic error, a missing or stale fact, a problem harder than any example, an unstable answer (different each run), or a dead-end requiring backtracking?

### 2. Match technique to failure

| Failure | Technique | Relative cost |
|---------|-----------|---------------|
| Skips steps, wrong multi-step logic | Chain-of-thought (few-shot with worked examples, or zero-shot "reason step by step"), or the model's native reasoning mode | ~1 call, more output tokens |
| Arithmetic / exact computation errors | Program-aided: model writes code, interpreter computes | 1 call + execution |
| Needs facts it doesn't have | ReAct: interleave reasoning with search/tool calls | Several calls |
| Problems harder than the examples (compositional) | Least-to-most: decompose into subproblems, solve in order feeding earlier answers forward | Several calls |
| Answers vary run to run | Self-consistency: sample N reasoning paths at temperature > 0, majority-vote the final answer | N calls |
| Needs exploration and backtracking (planning, puzzles, design choices) | Tree of thoughts: generate candidate steps, evaluate, expand the best, prune | Many calls |

### 3. Start with the cheapest that fits

Prefer native reasoning or CoT before multi-call methods. Use code for any computation. Escalate to voting or tree search only for high-value, verifiable problems.

### 4. Make answers extractable

Separate reasoning from the final answer (a delimited final-answer field or structured output) so voting, parsing, and evaluation work.

### 5. Measure accuracy and cost

Compare against the plain prompt on an eval set: accuracy, tokens, latency. Keep the technique only if the gain justifies the cost.

### 6. Combine sparingly

Common useful combinations: ReAct + PAL (tools include a code runner); CoT + self-consistency for high-stakes single answers. Avoid stacking techniques without measuring each.

## Rules

- Diagnose the failure type before choosing a technique.
- Computation goes to code, not to the model's head.
- Missing facts need tools or retrieval, not more reasoning.
- Multi-call techniques need a measured accuracy gain that justifies their cost.
- Keep the final answer separable from the reasoning.

## Examples

**Invoice math:** A model reasoning step by step still mis-added line items. Switching to program-aided reasoning (emit Python to sum, then report) removed the arithmetic errors at the same call count.

**Support classifier:** Adding "think step by step" to a sentiment classifier raised cost and latency with no accuracy gain on the eval — consistent with CoT helping mostly on math/symbolic tasks. It was removed.

**Scheduling puzzle:** Linear reasoning committed to an early infeasible assignment. A small tree search (3 candidates per step, model-scored, best-first) found valid schedules; used only for the nightly batch where cost was acceptable.

## Common Mistakes

- **CoT everywhere** regardless of task type.
- **Asking the model to compute** exact results instead of running code.
- **Self-consistency on open-ended text,** where there's no single answer to vote on.
- **Tree search for routine tasks,** multiplying cost for nothing.
- **No eval** — adopting a technique because the paper reported gains.

## When NOT to Use

- General prompt structure, role, examples, and format — use `design-prompt`.
- Running whole agents in parallel on alternatives — use `design-parallel-agent-fan-out`.
- The model fails because tools are badly described — use `design-agent-tool-interface`.
