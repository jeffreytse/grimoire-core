---
name: apply-reproducible-notebook-practices
description: Use when creating, editing, or sharing a Jupyter (or similar) notebook for an experiment, analysis, or tutorial — and it has out-of-order cells, hidden state from earlier runs, unpinned dependencies, giant outputs, or no stated question — so nobody else (or you next month) can re-run it and get the same result.
source: Adam Rule et al., "Ten Simple Rules for Writing and Sharing Computational Analyses in Jupyter Notebooks" (PLOS Computational Biology, 2019); João Felipe Pimentel et al., "A Large-Scale Study About Quality and Reproducibility of Jupyter Notebooks" (IEEE/ACM MSR, 2019); Greg Wilson et al., "Good Enough Practices in Scientific Computing" (PLOS Computational Biology, 2017); Project Jupyter documentation; openai/skills jupyter-notebook (Apache-2.0)
tags: [jupyter, notebooks, reproducibility, data-analysis, experiments, tutorials]
related: [design-data-pipeline, apply-evaluation-driven-development, apply-technical-writing-style, design-test-strategy]
---

# Apply Reproducible Notebook Practices

Make every notebook answer a stated question, run top to bottom from a clean kernel, pin its environment and randomness, keep cells small and outputs tidy, and move reusable logic out into tested modules.

## Why This Is Best Practice

**Adopted by:** Jupyter is the default interactive environment in data science and research; the Ten Simple Rules (PLOS Comp Bio, 2019) and Good Enough Practices (2017) are widely used guidance in research software engineering, and tools like papermill, nbstripout, and nbval exist to enforce these habits in production data teams.
**Impact:** A large empirical study of notebooks on GitHub (Pimentel et al., 2019) found that only a minority executed without errors and far fewer reproduced their stored results — mostly because of out-of-order execution, hidden state, and missing dependencies. Clean-kernel runs and pinned environments remove the most common causes.
**Why best:** Notebooks invite exploratory, non-linear execution; without explicit discipline the saved file no longer matches any real execution. Restart-and-run-all plus a pinned environment is a cheap, mechanical check that the document tells the truth.

Sources: Rule et al. (2019); Pimentel et al. (2019); Wilson et al. (2017); Project Jupyter docs

## Steps

### 1. Lock the intent and the kind

State in the first markdown cell: the question (experiment/analysis) or learning objective (tutorial), the audience, and what "done" looks like. Decide the kind: **experiment** (hypothesis, baseline, results, decision) or **tutorial** (concept, small steps, checkpoints, exercises).

### 2. Put setup at the top

One early cell for imports, one for configuration (paths, parameters, flags), and one that sets random seeds for every library used. No imports or config changes hidden later in the notebook. Parameters should be easy to change in one place (or injectable with papermill).

### 3. Pin the environment

Record dependencies in a lock file or `requirements.txt`/`environment.yml` next to the notebook, plus the Python version. Reference data by stable paths or versioned locations, never by "the file on my desktop".

### 4. Keep cells small and in story order

One step per code cell; a short markdown cell before each section saying what it does and what result to expect. Reorder cells so top-to-bottom is the real dependency order. Avoid redefining the same variable in multiple places.

### 5. For experiments, plan before running

List hypotheses, sweeps, and metrics before code. Start with the smallest runnable baseline end-to-end; add complexity only after it runs. Record key metrics in a small table and summarize findings in markdown next to the code that produced them. End with a decision: continue, pivot, or stop.

### 6. Keep outputs tidy

Show summaries (head of a table, key metrics, one plot) instead of thousands of rows or debug prints. Label plot axes and units. Never leave secrets, tokens, or personal data in cell outputs.

### 7. Extract reusable code

When a function is used twice or grows past a few dozen lines, move it into a `.py` module with tests and import it. The notebook orchestrates and explains; logic lives in code that can be reviewed and tested.

### 8. Verify with a clean run

Restart the kernel and run all cells. Fix any failure or changed result before sharing. If execution is impossible in your environment (e.g., missing GPU or data access), say so explicitly and explain how to validate. In CI, execute notebooks (nbval, nbmake, or papermill) for anything that must stay runnable.

### 9. Version-control sanely

Strip or minimize outputs before committing (nbstripout or a pre-commit hook) unless outputs are the deliverable; use notebook-aware diff tools (nbdime) for review. Edit notebooks with notebook tools rather than hand-editing raw JSON.

## Rules

- First cell states the question or objective.
- Restart-and-run-all must pass before sharing.
- Imports, config, and seeds at the top; environment pinned.
- One step per cell, in real execution order.
- Reusable logic in tested modules, not copied across notebooks.
- No secrets or raw personal data in outputs.

## Examples

**Prompt-variant experiment:** Title cell: "Does variant B raise exact-match accuracy on the 200-item eval set by ≥3 points?" Setup cell pins seed and model version; config cell holds dataset path and variants. Baseline cell runs variant A on 10 items end-to-end before the full run. Results table: A 71.5%, B 74.0%, with confidence intervals; markdown conclusion: "B better but within noise at n=200; expand to 1,000 items." Restart-and-run-all passes; scoring helpers moved to `eval_utils.py` with tests.

## Common Mistakes

- **Out-of-order execution** — the saved outputs came from a state the file can't recreate.
- **Hidden state** — a variable defined in a deleted cell still lives in the kernel.
- **No seeds or pinned versions** — results drift between runs and machines.
- **Giant outputs committed to git** — noisy diffs and leaked data.
- **Notebook as library** — copy-pasted functions across notebooks diverge.

## When NOT to Use

- Production pipelines and scheduled jobs — move the code to modules and use `design-data-pipeline`.
- Quick throwaway scratch exploration that will never be shared or re-run.
