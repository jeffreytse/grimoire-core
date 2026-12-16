---
name: configure-iterative-linear-solver
description: Use when a simulation or optimization spends most of its time solving sparse linear systems `Ax = b`, when a Krylov solver stagnates or needs thousands of iterations, when a direct solver runs out of memory, or when picking solver and preconditioner settings in PETSc, Trilinos, hypre, SciPy, or a commercial FEM/CFD code.
source: Saad, "Iterative Methods for Sparse Linear Systems" (2nd ed., SIAM, 2003); Barrett et al., "Templates for the Solution of Linear Systems" (SIAM, 1994); Benzi, "Preconditioning Techniques for Large Linear Systems — A Survey", J. Comput. Phys. 182 (2002); PETSc KSP and PC user manual; Trefethen & Bau, "Numerical Linear Algebra" (1997); HeshamFS/materials-simulation-skills linear-solvers (Apache-2.0)
tags: [linear-solvers, krylov-methods, preconditioning, sparse-matrices, conjugate-gradient, gmres, multigrid]
related: [diagnose-simulation-failure, plan-stable-simulation-time-step, design-numerical-simulation, run-grid-convergence-study]
---

# Configure Iterative Linear Solver

Match the Krylov method to the matrix's properties, choose a preconditioner suited to the problem's structure, set tolerances relative to the discretization error, and monitor convergence so the solver is fast and its answer trustworthy.

## Why This Is Best Practice

**Adopted by:** The method-by-matrix-property choices (CG for symmetric positive definite, MINRES for symmetric indefinite, GMRES/BiCGStab for nonsymmetric) and the central role of preconditioning are standard in Saad, the SIAM *Templates* book, and the PETSc and Trilinos documentation; algebraic multigrid (hypre BoomerAMG, Trilinos ML/MueLu, PETSc GAMG) is the default recommendation for elliptic problems.
**Impact:** The wrong method can fail to converge at all (CG on a nonsymmetric matrix); no or a weak preconditioner can make iteration counts grow with mesh refinement so large runs become infeasible; an over-tight tolerance wastes time, an over-loose one silently pollutes the solution.
**Why best:** Iterative solver performance depends almost entirely on matching method and preconditioner to the operator. A systematic choice with convergence monitoring replaces trial-and-error flag tuning.

Sources: Saad (2003); Barrett et al. (1994); Benzi (2002); PETSc manual; Trefethen & Bau (1997)

## Steps

### 1. Characterize the matrix

Record: size and nonzeros, symmetry, definiteness, diagonal dominance, the PDE it comes from (elliptic, advection-dominated, saddle-point), coupled fields/block structure, and expected conditioning (it grows as the mesh refines).

### 2. Decide direct versus iterative

Sparse direct (MUMPS, PARDISO, SuperLU, UMFPACK) is robust and often fastest for 2D problems and moderate 3D sizes, and for many right-hand sides. Iterative methods win in memory and time for large 3D problems. Try direct first when it fits in memory — it is also a reference answer for checking the iterative setup.

### 3. Pick the Krylov method by matrix property

| Matrix | Method |
|---|---|
| Symmetric positive definite | Conjugate Gradient (CG) |
| Symmetric indefinite | MINRES (or SYMMLQ) |
| Nonsymmetric | GMRES (restarted, e.g. 30–100) or BiCGStab; FGMRES if the preconditioner varies |
| Saddle point (Stokes, mixed) | MINRES/GMRES with block (Schur-complement) preconditioning |

### 4. Pick the preconditioner by structure

- Elliptic (diffusion, elasticity, pressure Poisson): algebraic multigrid — iteration counts stay nearly constant under refinement.
- General, moderate size: ILU(k)/ILUT; Jacobi only as a baseline.
- Multiphysics/blocks: field-split or block preconditioners, AMG on the elliptic blocks.
- Advection-dominated: ILU or AMG variants designed for nonsymmetric operators, with good node ordering.
For elasticity AMG, provide the near-null space (rigid body modes).

### 5. Set tolerances relative to the problem

Use a relative residual tolerance consistent with the discretization error (no point solving to 1e-14 when discretization error is 1e-4) and an absolute tolerance to stop on near-zero right-hand sides. Inside Newton, use inexact (Eisenstat–Walker-style) forcing terms rather than a fixed tight tolerance.

### 6. Monitor and diagnose

Log the residual history and iteration counts per solve. Stagnation in restarted GMRES → increase restart or strengthen the preconditioner. Iteration count growing with mesh refinement → the preconditioner does not scale (move to multigrid). Divergence or breakdown → check matrix assembly, boundary conditions, and that the method matches the symmetry.

### 7. Check the answer

Compute the true residual `‖b − Ax‖ / ‖b‖` (not just the preconditioned residual the solver reports) and compare with a direct solve on a small case.

## Rules

- Method matches matrix property; never CG on a nonsymmetric or indefinite matrix.
- Always precondition; measure iteration growth under mesh refinement.
- Tolerance matches discretization accuracy, with both relative and absolute limits.
- Verify true residuals, not just the solver's convergence flag.
- Record solver, preconditioner, tolerances, and iteration counts with results.

## Examples

**Pressure Poisson:** CG with Jacobi needed 1,800 iterations on 1M cells and 3,900 on 8M. Switching to CG + AMG gave 12 and 14 iterations, making the pressure solve a small fraction of the time step.

**Wrong method:** A convection–diffusion system solved with CG "converged" to a wrong answer on some runs and diverged on others. The matrix was nonsymmetric; GMRES(50) + ILU(1) converged consistently and matched a direct solve.

## Common Mistakes

- **Defaulting to GMRES + Jacobi** for everything.
- **Over-tight tolerances** that dominate runtime with no accuracy gain.
- **Ignoring iteration growth** with mesh size until the production run never finishes.
- **Trusting the preconditioned residual** when left preconditioning hides a large true residual.
- **Missing near-null-space information** for elasticity AMG.

## When NOT to Use

- Small or dense systems — a direct dense factorization (LAPACK) is simpler and faster.
- Nonlinear convergence problems where the linear solve is fine — investigate the Newton/Jacobian setup instead.
