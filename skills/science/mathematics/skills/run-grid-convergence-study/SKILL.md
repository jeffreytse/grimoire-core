---
name: run-grid-convergence-study
description: Use when reporting a result from a CFD, FEM, finite-difference, or other discretized simulation and you need to know how much of the answer is discretization error — when a reviewer asks for mesh independence, when refining the mesh or time step changes the result, or when "it looked converged" is the only evidence.
source: Roache, "Verification and Validation in Computational Science and Engineering" (1998) and "Quantification of Uncertainty in CFD" (Annu. Rev. Fluid Mech. 1997) — Grid Convergence Index; Celik et al., "Procedure for Estimation and Reporting of Uncertainty Due to Discretization in CFD Applications", ASME J. Fluids Eng. 130 (2008); ASME V&V 20-2009; Oberkampf & Roy, "Verification and Validation in Scientific Computing" (2010); HeshamFS/materials-simulation-skills convergence-study (Apache-2.0)
tags: [convergence-study, grid-convergence-index, richardson-extrapolation, discretization-error, verification, simulation]
related: [design-numerical-simulation, validate-code-with-manufactured-solutions, plan-stable-simulation-time-step, calculate-measurement-uncertainty]
---

# Run Grid Convergence Study

Solve the same problem on at least three systematically refined grids (or time steps), compute the observed order of accuracy, extrapolate, and report a Grid Convergence Index as the numerical uncertainty of each quantity of interest.

## Why This Is Best Practice

**Adopted by:** Roache's Grid Convergence Index is the procedure required by the ASME *Journal of Fluids Engineering* editorial policy (Celik et al. 2008) and is embedded in ASME V&V 20 for solution verification; Oberkampf & Roy treat it as the standard estimate of discretization error.
**Impact:** Without it, a reported value carries an unknown numerical error that can exceed the physical effect being studied; "mesh independence" claims based on two grids that happen to agree are routinely wrong.
**Why best:** Comparing just two meshes cannot distinguish convergence from coincidence or oscillation. Three grids give the observed order, show whether you are in the asymptotic range, and yield an error band with a stated safety factor.

Sources: Roache (1997, 1998); Celik et al., ASME JFE 130 (2008); ASME V&V 20-2009; Oberkampf & Roy (2010)

## Steps

### 1. Pick the quantities of interest

Choose a few scalar outputs that matter for the conclusion (drag coefficient, peak temperature, reaction rate) — not only global residuals. Each gets its own convergence analysis.

### 2. Build systematically refined grids

Three or more grids, refined in all directions with a constant ratio `r = h_coarse / h_fine`, preferably `r ≥ 1.3` (Celik et al.). Refine the *whole* mesh consistently, keeping topology and grading the same; for unstructured meshes use the representative size `h = (V / N)^(1/d)`. Converge iterative and time-stepping errors well below the expected discretization error on every grid first.

### 3. Compute the observed order

With solutions `f1` (fine), `f2`, `f3` (coarse) and constant `r`:
`p = ln((f3 − f2) / (f2 − f1)) / ln(r)`.
If `(f3 − f2)/(f2 − f1) < 0`, convergence is oscillatory — report it and do not compute a GCI from these three grids. Compare `p` with the scheme's formal order.

### 4. Extrapolate and estimate the error

Richardson extrapolation: `f_ext = f1 + (f1 − f2) / (r^p − 1)`.
Relative error `e21 = |(f1 − f2) / f1|`.
`GCI_fine = Fs × e21 / (r^p − 1)` with safety factor `Fs = 1.25` for three or more grids (use `Fs = 3` if only two grids and an assumed `p`).

### 5. Check the asymptotic range

`GCI_32 / (r^p × GCI_21) ≈ 1` indicates the grids are in the asymptotic range. If `p` is far from the formal order or this ratio is far from 1, refine further rather than report.

### 6. Report

For each quantity: grid sizes, `r`, `f1..f3`, observed `p`, `f_ext`, and `GCI_fine` as a ± band. Present the result as `f1 ± GCI` and compare that band with the effect size or the experimental uncertainty you are drawing conclusions about.

## Rules

- Minimum three grids; two grids give no observed order.
- Constant refinement ratio across all directions, ideally `r ≥ 1.3`.
- Iterative convergence error must be much smaller than the discretization error.
- Report per quantity of interest; local quantities converge slower than integrals.
- Oscillatory or non-asymptotic behavior is reported, not hidden.
- The same procedure applies to time step size for transient problems.

## Examples

**Drag coefficient:** Grids of 0.5M, 1.4M, 4.0M cells (`r ≈ 1.42`) give Cd = 0.3290, 0.3247, 0.3232. Ratio (0.3290−0.3247)/(0.3247−0.3232) = 2.87; `p = ln 2.87 / ln 1.42 ≈ 3.0` against a formal order of 2 — suspicious; a fourth grid showed `p ≈ 2.1`, and the reported value became 0.3232 ± 0.4%.

**False independence:** Two meshes agreed to 0.1% on peak stress, but a third, finer mesh moved it 6% — the first two were on either side of a non-monotone convergence path.

## Common Mistakes

- **Two-grid "mesh independence"** with no observed order.
- **Refining only near a feature** and calling it a refinement study.
- **Unconverged iterative residuals** contaminating the differences between grids.
- **Reporting only residual plots** instead of quantities of interest.
- **Applying GCI to oscillatory convergence**, producing a meaningless band.

## When NOT to Use

- Checking that the code solves its equations correctly — that is code verification; use `validate-code-with-manufactured-solutions`.
- Comparing the model with experiments — that is validation; see `design-numerical-simulation`.
- Stochastic simulations where sampling error dominates — estimate statistical error instead.
