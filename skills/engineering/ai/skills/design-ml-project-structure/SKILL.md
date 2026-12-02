---
name: design-ml-project-structure
description: Use when starting a machine-learning or data-science project, or when an existing one is a pile of numbered notebooks, hard-coded paths, untracked datasets, and results nobody can reproduce — and you need a repo layout that separates exploration from reusable code, data, configs, and models.
source: 'DrivenData, "Cookiecutter Data Science" (v2), drivendata.github.io/cookiecutter-data-science; Sculley et al., "Hidden Technical Debt in Machine Learning Systems", NeurIPS 2015; Pineau et al., "Improving Reproducibility in Machine Learning Research (A Report from the NeurIPS 2019 Reproducibility Program)", JMLR 22, 2021; Iterative, DVC documentation; Wilson et al., "Good Enough Practices in Scientific Computing", PLOS Computational Biology 13(6), 2017'
tags: [project-structure, machine-learning, data-science, reproducibility, notebooks, mlops]
related: [design-ml-pipeline, design-repository-layout, write-eval-suite, audit-training-data-integrity]
---

# Design ML Project Structure

Lay out an ML project so that **notebooks explore, packages do the work, data is immutable and versioned, configs drive experiments, and every model artifact can be traced to code, data, and parameters.**

## Why This Is Best Practice

**Adopted by:**
- Cookiecutter Data Science (DrivenData) is the most widely used ML project template, used across industry and academia.
- Its principles (immutable raw data, notebooks for exploration only, code in a package) also appear in Kedro (QuantumBlack/McKinsey), the NeurIPS reproducibility checklist, and MLOps platforms (MLflow, DVC, Weights & Biases).

**Impact:**
- Sculley et al. (2015) showed that most real-world ML system complexity lies *outside* the model code ("glue code", pipeline jungles, configuration debt). Structure is how that debt is contained.
- The NeurIPS reproducibility program (Pineau et al., 2021) found that releasing code and following a reproducibility checklist improved the ability of others to reproduce results.

**Why best:**
- Notebook-only projects mix exploration, data cleaning, and training in hidden-state cells. They can't be tested, reviewed, or rerun reliably.
- Separating stable code from exploration, and data and configs from code, makes experiments reproducible and lets the same code move to production pipelines (see `design-ml-pipeline`).

Sources: Cookiecutter Data Science v2 docs. Sculley, D. et al. (2015), NeurIPS. Pineau, J. et al. (2021), *JMLR* 22(164). DVC docs. Wilson, G. et al. (2017), *PLOS Comp Bio* 13(6), e1005510.

## Steps

1. **Scaffold from a standard template** (`ccds` for Cookiecutter Data Science v2, or `kedro new`) rather than an empty folder.

2. **Use this layout:**
   ```
   data/
     raw/          # immutable original data, never edited
     interim/      # intermediate transformed data
     processed/    # final datasets for modeling
     external/     # third-party data
   notebooks/      # exploration only: 1.0-jd-initial-eda.ipynb
   src/<project>/  # importable package: the real code
     data/         # loading, cleaning, splitting
     features/     # feature engineering
     models/       # train.py, predict.py, model definitions
     evaluation/   # metrics, plots, error analysis
     config.py     # paths and settings
   configs/        # experiment configs (YAML/Hydra): data, model, training params
   models/         # serialized models (git-ignored; tracked by DVC/MLflow)
   reports/figures/
   tests/
   pyproject.toml  # pinned deps; lockfile (uv.lock / poetry.lock)
   dvc.yaml | Makefile  # reproducible pipeline: data → features → train → evaluate
   README.md
   ```

3. **Treat raw data as immutable.** Never modify `data/raw`. Every derived dataset must be reproducible from raw data plus code. Keep data out of git: version it with DVC, LakeFS, or object-store paths with checksums.

4. **Keep notebooks for exploration and communication only.**
   - Name them `<order>-<initials>-<description>.ipynb`.
   - Once logic is reused or stabilizes, move it into `src/` and import it.
   - Strip outputs before committing (nbstripout) or pair notebooks with scripts (Jupytext) so diffs are reviewable.

5. **Drive experiments with configs, not code edits.** Hyperparameters, data paths, and seeds live in `configs/` (Hydra/OmegaConf/YAML). One command reproduces a run: `python -m project.models.train experiment=baseline`.

6. **Track every experiment.** Log parameters, metrics, code version (git SHA), data version, and artifacts with MLflow, W&B, or DVC experiments. A model with no lineage is not deployable.

7. **Define the pipeline as code:** `dvc.yaml` stages or Makefile targets (`make data`, `make features`, `make train`, `make evaluate`), so the full workflow reruns end to end with caching.

8. **Test the parts that break silently:** data schemas and validation (pandera, Great Expectations), feature functions, train/test split leakage, and a small smoke-training run in CI. Keep evaluation suites versioned (see `write-eval-suite`).

9. **Pin the environment.** Use a lockfile, Python version, and CUDA/base image (Dockerfile or devcontainer), plus fixed random seeds for reproducibility.

## Rules

- Raw data is read-only. Everything else is regenerable.
- Reusable code lives in a package with tests, not in notebooks.
- No hard-coded absolute paths. Use config or a paths module.
- Data, models, and secrets stay out of git. Track data and models with dedicated tools.
- Every reported result traces to a commit, a config, and a data version.

## Common Mistakes

- **`final_v3_REAL.ipynb`.** Logic only exists in notebook cells that depend on execution order.
- **Committing large datasets or model weights to git.** Bloated repos. Use DVC, LFS, or an artifact store.
- **Changing hyperparameters in code** between runs. Results become unreproducible. Use configs and tracking.
- **Data leakage through preprocessing** fitted on the full dataset before the split. Test for it.
- **No environment pinning.** "It worked on my GPU box" can't be reproduced.

## Examples

**Churn model:** `data/raw/events.parquet` is tracked by DVC. `src/churn/features/build.py` creates features. `configs/model/xgb.yaml` holds parameters. Running `dvc repro` rebuilds features, trains, and writes `reports/metrics.json`. MLflow logs the run with the git SHA. Notebooks under `notebooks/` only import from `churn.*`.

**LLM fine-tuning project:** `src/ft/data/` holds prompt formatting and dedup, `configs/train/lora-8b.yaml` the run config, `src/ft/evaluation/` the eval harness. Checkpoints go to object storage, and only their URIs and hashes are tracked.

## When NOT to Use

- **One-off analyses** answered in a single notebook that won't be rerun.
- **Teams on an opinionated platform** (Kedro, Metaflow, SageMaker Pipelines, Databricks). Follow its project conventions, which embody the same principles.
