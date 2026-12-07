# Quadratic preheating without expansion in the spectator modes

## Physical setup

We consider a quadratic inflaton potential with a scalar spectator
field $\chi$ coupled to the inflaton $\phi$ through

$$
V(\phi,\chi)=\frac12 m_\phi^2\phi^2+\frac12 g^2\phi^2\chi^2.
$$

The homogeneous inflaton evolves in a prescribed matter-dominated
background according to

$$
\ddot{\phi}+3H\dot{\phi}+m_\phi^2\phi=0.
$$

Expansion is neglected in the spectator-mode equations, which take
the form

$$
\ddot{\chi}_k+\omega_k^2(t)\chi_k=0,
\qquad
\omega_k^2(t)=k^2+g^2\phi^2(t).
$$

The designation *without expansion* therefore refers specifically to
the spectator-mode dynamics, while expansion is retained in the
homogeneous inflaton evolution.

The spectator field is treated within the prescribed-background
approximation. Backreaction calculations provide diagnostic estimates
of its validity, without evolving the homogeneous inflaton
self-consistently with the produced fluctuations.

## Notebook organization

| Notebook | Contents |
|---|---|
| `Quadratic Preheating.nb` | Background evolution, spectator dynamics, occupation numbers, field spectra, effective growth rates, backreaction estimates, and gravitational sources. |
| `Generate Mode Bank.nb` | Generation of sampled spectator modes and associated quantities for reuse in spectrum integrations. |

The mode bank allows the numerical solutions of the spectator-mode
equations to be reused in subsequent calculations, reducing the
computational cost of spectrum integrations.

## Numerical checks

The `numerical checks/` folder contains complementary notebooks
investigating the sensitivity of the results to numerical settings
and computational prescriptions.

| Notebook | Contents |
|---|---|
| `Interpolation Order Checks.nb` | Sensitivity of reconstructed modes and calculated spectra to interpolation order. |
| `Time Cutoff Checks.nb` | Dependence of gravitational-wave and perturbation-source spectra on the final integration time. |
| `GW Prescription Comparison.nb` | Comparison of WKB-based subtraction and occupation-number weighting prescriptions for gravitational-wave spectra. |

The first two notebooks investigate the numerical convergence and
stability of the results. The prescription comparison additionally
examines methodological differences in the treatment of vacuum
contributions.

## Getting started

The notebooks require Wolfram Mathematica (tested with
Mathematica 15). Several calculations use parallel kernels.

1. Download or clone the repository.
2. Review the physical parameters, integration limits, sampling
   grids, and solver settings.
3. Evaluate `Generate Mode Bank.nb` to generate the required mode bank.
4. Open `Quadratic Preheating.nb` in a fresh kernel and evaluate its
   sections in order, loading the corresponding bank where indicated.
5. Run the numerical checks with matching parameters and input data.

Check the bank-loading paths before execution, particularly for
notebooks inside `numerical checks/`. The bank must cover the momentum
and time ranges required by the selected calculation.

Generated `.mx` files are computational caches. Some sections reuse
saved results when these files exist. After changing physical parameters,
numerical settings, or calculation prescriptions, move aside the
affected caches and recompute the corresponding results.

Regenerate the mode bank when changing the background, mode equations,
initial conditions, or bank sampling grids. Bank generation and
spectrum integrations can be computationally expensive.
