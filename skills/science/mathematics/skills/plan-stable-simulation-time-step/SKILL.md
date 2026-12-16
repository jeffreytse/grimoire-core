---
name: plan-stable-simulation-time-step
description: Use when setting the time step or time integrator for a transient simulation — explicit or implicit, CFD, heat transfer, structural dynamics, molecular dynamics, phase-field, or ODE systems — especially when a run blows up to NaN, oscillates, or is so slow that someone wants to "just raise dt".
source: Courant, Friedrichs & Lewy (1928) — CFL condition; LeVeque, "Finite Volume Methods for Hyperbolic Problems" (2002); Hairer & Wanner, "Solving Ordinary Differential Equations II — Stiff and Differential-Algebraic Problems" (2nd ed., 1996); Hairer, Nørsett & Wanner, "Solving ODEs I" (1993) — adaptive step-size control; Frenkel & Smit, "Understanding Molecular Simulation" (2002); HeshamFS/materials-simulation-skills numerical-stability and time-stepping (Apache-2.0)
tags: [time-stepping, cfl-condition, stiffness, numerical-stability, implicit-methods, adaptive-time-step, simulation]
related: [design-numerical-simulation, run-grid-convergence-study, diagnose-simulation-failure, apply-differential-equations]
---

# Plan Stable Simulation Time Step

Derive the time step from the stability limits of the physics present, decide explicit versus implicit from stiffness, then let accuracy — not just stability — set the final step, with adaptive control and checks that the result does not depend on it.

## Why This Is Best Practice

**Adopted by:** The CFL condition (Courant–Friedrichs–Lewy, 1928) bounds explicit schemes for wave and advection problems in every CFD text (LeVeque 2002); the explicit diffusion limit `dt ≤ dx²/(2dα)` is standard numerical-analysis material; stiff-solver theory (Hairer & Wanner) and embedded error-controlled step-size adaptation underlie production ODE solvers (SUNDIALS CVODE, MATLAB `ode15s`, SciPy `solve_ivp`).
**Impact:** A step above the stability limit diverges; a step at the limit may be stable yet inaccurate; a step far below wastes compute by orders of magnitude. Stiff problems integrated explicitly can need millions of steps that an implicit method takes in hundreds.
**Why best:** Picking `dt` by trial and error confuses stability with accuracy and hides which physics is limiting. Computing each limit names the bottleneck and the right fix (implicit treatment, IMEX, or mesh change).

Sources: Courant, Friedrichs & Lewy (1928); LeVeque (2002); Hairer & Wanner (1996); Hairer, Nørsett & Wanner (1993); Frenkel & Smit (2002)

## Steps

### 1. List every time scale in the model

For each physical process compute its limit on the finest cell size `dx`:
- Advection: `dt ≤ C × dx / |u|`, Courant number `C ≤ 1` (scheme-dependent, often 0.5–0.9 in practice).
- Waves/acoustics: `dt ≤ C × dx / (|u| + c)`.
- Explicit diffusion (forward Euler, central): `dt ≤ dx² / (2 d α)` in `d` dimensions.
- Reactions or relaxation: `dt` well below the fastest rate constant `1/k`.
- Molecular dynamics: a fraction of the fastest vibration period (constrain bonds to hydrogen or use smaller steps).
The smallest is the explicit stability limit.

### 2. Detect stiffness

If the ratio of slowest to fastest time scale is large and you care about the slow dynamics, the problem is stiff. Explicit methods will be stability-limited by the fast scale you do not need to resolve.

### 3. Choose the integrator class

- Non-stiff, short fast scales you need to resolve: explicit (RK, leapfrog/Verlet for Hamiltonian systems).
- Stiff: implicit (BDF, implicit RK, backward Euler for robustness) — each step costs a nonlinear solve.
- Mixed: IMEX — implicit for the stiff terms (diffusion, reactions), explicit for the rest (advection).
Prefer symplectic integrators for long-time conservative dynamics.

### 4. Set dt by accuracy, then stability

Implicit methods are stable at large `dt` but can be badly inaccurate; pick `dt` so the dynamics of interest are resolved by enough steps per period. Use embedded error estimates with relative and absolute tolerances to adapt `dt` automatically, with limits on growth per step (e.g. ≤ 2×) and a minimum step that triggers an error rather than stalling.

### 5. Ramp difficult starts

Impulsive starts, sudden loads, and discontinuous initial conditions often need a smaller initial `dt` or a ramped load. Let the adaptive controller grow `dt` afterward.

### 6. Verify step independence

Repeat with `dt/2` (or tighter tolerances) and compare the quantities of interest; include temporal error in the convergence study (`run-grid-convergence-study`). Check conserved quantities (mass, energy) drift over the run.

## Rules

- Compute each stability limit explicitly; do not guess `dt`.
- Stability is necessary, accuracy is the goal — "it didn't blow up" is not verification.
- Refining the mesh tightens explicit limits (linearly for advection, quadratically for diffusion); recompute after every mesh change.
- Prefer adaptive error control with logged step sizes over a fixed hand-tuned `dt`.
- Record integrator, tolerances, and `dt` history with the results.

## Examples

**Diffusion bottleneck:** An explicit reaction–diffusion run with `dx = 1 µm`, `α = 1e-9 m²/s` in 2D had `dt ≤ (1e-6)² / (4 × 1e-9) = 2.5e-4 s`, while the dynamics of interest evolved over minutes. Switching diffusion to implicit (IMEX) allowed `dt` set by reaction accuracy, about 100× larger.

**Stable but wrong:** Backward Euler at a large `dt` damped a physical oscillation to nothing. Halving `dt` changed the amplitude by 40%; a second-order BDF with error control recovered the oscillation.

## Common Mistakes

- **Raising `dt` until it diverges, then backing off slightly** — the result sits at the edge of stability with no accuracy check.
- **Forgetting the quadratic diffusion limit** after refining the mesh.
- **Using implicit methods as a free pass** to take steps that skip the physics.
- **Fixed `dt` through a startup transient** that needs smaller steps only briefly.
- **Non-symplectic integrators** for long Hamiltonian runs, causing energy drift.

## When NOT to Use

- Steady-state problems solved by pseudo-time marching purely as an iterative solver — convergence of the steady residual matters, not time accuracy.
- Diagnosing a run that already failed for unknown reasons — start with `diagnose-simulation-failure`.
