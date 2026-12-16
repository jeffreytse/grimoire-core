---
name: validate-code-with-manufactured-solutions
description: Use when writing or changing a PDE solver, discretization, boundary condition, or physics module and you need evidence that the code actually solves the stated equations at the designed order of accuracy — when there is no analytical solution for the real problem, or when a refactor may have broken a term that regression tests would not catch.
source: Roache, "Code Verification by the Method of Manufactured Solutions", ASME J. Fluids Eng. 124 (2002); Salari & Knupp, "Code Verification by the Method of Manufactured Solutions", Sandia SAND2000-1444 (2000); Oberkampf & Roy, "Verification and Validation in Scientific Computing" (2010), ch. 5–6; ASME V&V 10 and V&V 20; HeshamFS/materials-simulation-skills benchmark-and-mms-planner (Apache-2.0)
tags: [method-of-manufactured-solutions, code-verification, order-of-accuracy, pde-solvers, scientific-computing, testing]
related: [run-grid-convergence-study, design-numerical-simulation, apply-differential-equations, plan-stable-simulation-time-step]
---

# Validate Code With Manufactured Solutions

Choose a smooth analytic function as the "exact" solution, derive the source term that makes it satisfy your equations, run the solver on a sequence of refined grids, and confirm the error falls at the scheme's formal order — proving the implementation, not just its plausibility.

## Why This Is Best Practice

**Adopted by:** The Method of Manufactured Solutions (MMS) is the code-verification technique recommended by Roache, Salari & Knupp at Sandia, Oberkampf & Roy, and the ASME V&V standards; it is used in verification suites of production codes in nuclear, aerospace, and national-lab simulation software.
**Impact:** Order-of-accuracy testing detects missing terms, wrong signs, incorrect boundary implementations, and wrong-order stencils that still produce plausible-looking results. Comparing with "reasonable" output or with a previous run cannot detect a bug that was always there.
**Why best:** Exact analytical solutions exist only for simplified problems that skip many terms. MMS exercises every term of the full equations with arbitrary coefficients and geometry, and the observed convergence rate is a sharp, quantitative pass/fail criterion.

Sources: Roache, ASME JFE 124 (2002); Salari & Knupp, SAND2000-1444; Oberkampf & Roy (2010)

## Steps

### 1. Write the governing operator precisely

`L(u) = 0` including every term the code implements: advection, diffusion, sources, nonlinear coefficients, time derivatives, coupling terms. Note the formal order of each discretization in space and time.

### 2. Manufacture a solution

Pick smooth, non-trivial functions (sums of sines, exponentials, polynomials) such that:
- every term is exercised and of comparable magnitude (no term negligibly small),
- all derivatives the scheme uses are non-zero and bounded,
- physical constraints hold if the code enforces them (positive density, temperature).
Avoid functions the scheme reproduces exactly (e.g. linear solutions for a second-order scheme).

### 3. Derive the source term symbolically

Compute `S = L(u_m)` with a computer algebra system (SymPy, Maple, Mathematica) and generate code from it. Add `S` as a source term; set boundary and initial conditions from `u_m`.

### 4. Run a refinement sequence

At least three, ideally four or more, systematically refined grids with constant ratio. For transient problems refine time and space together at the ratio that keeps their error contributions balanced, or isolate each.

### 5. Measure discrete error norms

Compute `L2` and `L∞` norms of `u_h − u_m` at each level. Observed order between levels: `p = ln(E_coarse / E_fine) / ln(r)`.

### 6. Judge against the formal order

Pass: observed order approaches the formal order as `h → 0` for every variable and norm. A lower order localizes a bug: test boundary conditions, each term, and each variable separately (switch terms off by choosing `u_m` or coefficients) to isolate it.

### 7. Keep it as a regression test

Add the coarsest two or three levels to CI with an assertion on the observed order (with tolerance), so future refactors cannot silently degrade accuracy.

## Rules

- Exercise every term and boundary condition type the code supports.
- Derive source terms symbolically and generate code; hand derivation is a source of bugs.
- Judge by observed order of accuracy, not by error magnitude alone.
- Verify each variable and both `L2` and `L∞` norms; `L∞` exposes boundary errors.
- MMS verifies code, not physics: a manufactured solution need not be physically realistic.

## Examples

**Boundary bug found:** A second-order finite-volume heat solver showed order 2.0 in `L2` but 1.0 in `L∞`. Turning off interior terms localized it to a first-order Neumann boundary ghost-cell formula. After the fix, both norms converged at 2.0.

**Missing term:** A manufactured solution with variable conductivity `k(x)` showed order 0 (error did not decrease). The code ignored the `∇k · ∇T` term from the product rule; constant-`k` benchmarks had never revealed it.

## Common Mistakes

- **Manufactured solutions too simple** (polynomials of low degree) that the scheme reproduces exactly, hiding errors.
- **Terms of vastly different size**, so a bug in a small term never shows in the error.
- **Only checking that error is "small"** rather than its rate of decrease.
- **Iterative solver tolerance too loose**, flattening the convergence curve.
- **Skipping boundary conditions** by using periodic domains only.

## When NOT to Use

- Estimating the discretization error of a production run — that is solution verification; use `run-grid-convergence-study`.
- Assessing whether the model represents reality — that is validation against experiments.
- Codes without a deterministic discretized operator (e.g. pure Monte Carlo transport) — use statistical convergence tests.
