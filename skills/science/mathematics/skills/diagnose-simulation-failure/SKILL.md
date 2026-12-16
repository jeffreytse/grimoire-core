---
name: diagnose-simulation-failure
description: Use when a scientific or engineering simulation crashes, diverges to NaN, stalls, is killed by the scheduler, or finishes with nonsense — CFD, FEM, molecular dynamics, DFT, phase-field, or any HPC solver run — and the tempting move is to change several settings at once and resubmit.
source: Oberkampf & Roy, "Verification and Validation in Scientific Computing" (2010) — separating code, numerical, and model errors; Zeller, "Why Programs Fail" (2nd ed., 2009) — systematic debugging and one change at a time; Kelley, "Solving Nonlinear Equations with Newton's Method" (SIAM, 2003); Slurm documentation — job exit codes and OOM reporting; HeshamFS/materials-simulation-skills simulation-failure-triage (Apache-2.0)
tags: [simulation, debugging, hpc, divergence, triage, numerical-methods, root-cause]
related: [plan-stable-simulation-time-step, configure-iterative-linear-solver, design-numerical-simulation, apply-hypothesis-driven-debugging, bisect-regression]
---

# Diagnose Simulation Failure

Preserve the evidence, classify the failure as a setup, resource, numerical, or physical-model problem from its earliest symptom, then retry with one controlled change at a time until the cause is confirmed.

## Why This Is Best Practice

**Adopted by:** Verification and validation practice (Oberkampf & Roy) separates errors from input/setup, code, numerics, and model form because each has a different remedy; systematic debugging (Zeller) insists on reproducing, isolating, and changing one variable at a time; HPC centres document scheduler exit codes so users can distinguish resource kills from application faults.
**Impact:** Shotgun fixes — smaller `dt`, a different preconditioner, and new physics settings in one resubmission — sometimes make the run finish but leave the cause unknown, burn allocation hours, and can produce a run that completes with physically meaningless results.
**Why best:** The last log line is usually a downstream symptom. Classifying by the first anomaly and changing one thing per retry converges on the cause with the fewest expensive reruns.

Sources: Oberkampf & Roy (2010); Zeller, *Why Programs Fail* (2009); Kelley (2003); Slurm docs; HeshamFS/materials-simulation-skills

## Steps

### 1. Preserve everything before rerunning

Copy the input deck, full logs (stdout, stderr, solver log), scheduler output and exit code, the executable/version and build flags, module environment, node list, and the last checkpoint. Do not overwrite the failed run directory.

### 2. Find the first anomaly, not the last line

Scan back from the crash to the first warning or unusual trend: residuals starting to grow, a time step being cut repeatedly, a negative density or Jacobian, a temperature exceeding bounds, a nonlinear solver needing more iterations each step, memory climbing.

### 3. Classify

| Class | Typical signatures |
|---|---|
| Setup | Missing file, unknown keyword, missing potential/pseudopotential/material parameter, unit mismatch, fails at step 0 |
| Resource | Scheduler `OUT_OF_MEMORY`, `bad_alloc`, walltime exceeded, disk quota, MPI rank lost |
| Code fault | Segfault/signal 11, assertion failure, differs between compilers or core counts |
| Numerical | Residual growth, NaN after many steps, CFL warnings, linear/nonlinear solver non-convergence, inverted elements |
| Model | Runs stably but violates conservation or physical bounds, unphysical phases, results insensitive to inputs that should matter |

A plain "killed" with no OOM or walltime message stays ambiguous until the scheduler accounting confirms it.

### 4. Reproduce small and fast

Restart from the last good checkpoint, or shrink the problem (coarser mesh, fewer atoms, shorter time) while keeping the failure. A reproduction that takes minutes beats a 12-hour resubmit.

### 5. Retry with exactly one change per hypothesis

Order by cost and likelihood: fix setup inputs; then resources; then numerics (`dt` per `plan-stable-simulation-time-step`, solver settings per `configure-iterative-linear-solver`, mesh quality); then model choices. Record each attempt: change, outcome, interpretation.

### 6. Stop when the result is no longer meaningful

If making the run finish requires disabling a physical term, clamping values, or loosening tolerances beyond what verification supports, stop and escalate to a model question.

### 7. Confirm and verify

A run that now completes has only regained execution. Check conservation, physical bounds, and convergence of the quantities of interest before using the result.

## Rules

- Never overwrite the failing run's evidence.
- Diagnose from the first anomaly, not the crash line.
- One controlled change per retry, logged.
- Distinguish resource kills from application faults using scheduler accounting.
- "It runs now" is not "it is correct" — verify afterward.

## Examples

**Not a walltime problem:** A job "killed" at 9 hours was resubmitted with 24 hours and died again. Scheduler accounting showed `OUT_OF_MEMORY`; memory grew each output step due to an unclosed file handle in a custom output routine.

**First anomaly:** A CFD run ended in NaN at step 41,200, but the log showed the nonlinear iteration count rising from 4 to 25 starting at step 38,900 as an inflow ramp reached full velocity. The CFL number had reached 3 near a refined wall region; reducing `dt` during the ramp fixed it without touching the solver.

## Common Mistakes

- **Changing several settings at once** and never learning which one mattered.
- **Treating the segfault line as the root cause** when the input was wrong.
- **Bumping walltime or memory blindly** without reading the exit reason.
- **Clamping or limiting variables** to suppress a NaN, hiding a physics or setup error.
- **Declaring success when the run completes** without checking conservation and bounds.

## When NOT to Use

- Designing the time step or solver before any run — use `plan-stable-simulation-time-step` and `configure-iterative-linear-solver`.
- Quantifying discretization error of a successful run — use `run-grid-convergence-study`.
