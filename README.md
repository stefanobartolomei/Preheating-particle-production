# Preheating and gravitational particle production

## Abstract

This repository contains Mathematica notebooks for studying particle production and gravitational sources during post-inflationary preheating. The calculations follow the dynamics of a scalar spectator field coupled to an oscillating inflaton, examining resonant amplification, occupation numbers, field spectra, and backreaction estimates.

The amplified spectator fluctuations are used to evaluate gravitational-wave spectra and source correlators for scalar, vector, and tensor metric perturbations. The latter include time-like configurations relevant to particle production induced by gravitational inhomogeneities.

The repository is organized by physical scenario, with supporting numerical checks provided alongside the main calculations.

## Physical model

The current calculations consider a quadratic inflaton potential and a scalar spectator field interacting through

$$
V(\phi,\chi) = \frac{1}{2}m_\phi^2\phi^2 + \frac{1}{2}g^2\phi^2\chi^2.
$$

The initial resonance strength is parametrized by

$$
Q=\frac{g^2\phi_{\mathrm{in}}^2}{4m_\phi^2}.
$$

The notebooks study the spectator dynamics through complementary descriptions based on mode functions, Bogoliubov coefficients, and occupation numbers. WKB approximations provide reference solutions and enter the comparison of subtraction prescriptions.

## Scenarios

The repository is organized by physical scenario. Each scenario folder
contains its main calculations and supporting numerical checks.

Both scenarios consider a scalar spectator field coupled to an
oscillating inflaton with a quadratic potential. They differ in the
treatment of cosmic expansion in the spectator dynamics.

| Scenario | Treatment of expansion | Availability |
|---|---|---|
| Quadratic preheating without expansion in the spectator modes | The homogeneous inflaton evolves in a prescribed matter-dominated background; expansion is neglected in the spectator-mode equations. | Available |
| Quadratic preheating with expansion in the spectator modes | Expansion is included in the spectator-mode dynamics as well as in the homogeneous background evolution. | Planned |

The label “without expansion” refers specifically to the spectator-mode
approximation, rather than to the entire calculation.

## Notebook contents

The notebook organization follows a common workflow across scenarios:
background and spectator evolution, mode-bank generation, spectrum
calculations, and numerical checks.

The available scenario uses the following layout, which also serves
as the intended organization for additional scenarios:

| Notebook | Purpose |
|---|---|
| `Quadratic Preheating.nb` | Main calculation: background evolution, spectator dynamics, occupation numbers, field spectra, backreaction estimates, and gravitational sources. |
| `Generate Mode Bank.nb` | Generates sampled mode data for reuse in spectrum integrations. |
| `numerical checks/Interpolation Order Checks.nb` | Examines the sensitivity of reconstructed modes and spectra to interpolation order. |
| `numerical checks/Time Cutoff Checks.nb` | Examines the dependence of the calculated spectra on the final integration time. |
| `numerical checks/GW Prescription Comparison.nb` | Compares prescriptions for treating the vacuum contribution to the gravitational-wave spectrum. |

The checks assess numerical sensitivity and methodological choices.
Their parameters and input data must match the scenario being studied.
Additional notebooks may be included for scenario-specific calculations.

## Requirements and use

The notebooks require Wolfram Mathematica. Several calculations use
parallel kernels.

1. Select the scenario folder.
2. Review its physical parameters, integration limits, and numerical settings.
3. Generate the required mode bank using `Generate Mode Bank.nb`.
4. Evaluate the main notebook in order, loading the corresponding bank
   where indicated.
5. Run the numerical checks using consistent parameters and input paths.

Mode banks and other generated `.mx` files belong to a specific
calculation. Reuse them only when their physical assumptions, parameters,
sampling grids, and numerical conventions match the intended calculation.

When changing these settings, regenerate the affected data. Cached
spectrum results must also be recomputed when their inputs or calculation
prescription change.

Backreaction estimates diagnose the validity of the prescribed-background
approximation; they do not constitute a self-consistent evolution of the
background coupled to the produced fluctuations.

## Requirements and execution

The notebooks require Wolfram Mathematica. Several calculations use
parallel kernels. Git is optional and is used only to download and
manage the repository.

### Download

Clone the repository:

git clone https://github.com/stefanobartolomei/Preheating-particle-production.git

Alternatively, download and extract the repository ZIP from GitHub.

### Run the current scenario

1. Open the `Quadratic Preheating no expansion` folder.
2. Open `Generate Mode Bank.nb` in Mathematica.
3. Review the physical parameters, integration interval, momentum grid,
   time sampling, and solver settings.
4. Evaluate the notebook from the beginning to generate `BankChi.mx`.
   Keep the bank in the scenario folder.
5. Open `Quadratic Preheating.nb` in a fresh kernel. Use physical
   parameters and conventions consistent with the generated bank,
   then evaluate its sections in order.

The main notebook computes the background and spectator dynamics,
particle spectra, backreaction estimates, and gravitational sources.
Bank generation and spectrum integrations can be computationally
expensive.

### Numerical checks

The notebooks in `numerical checks` examine interpolation order,
integration-time cutoff, and GW-spectrum prescriptions.

Before running a check, confirm that its bank-loading path points to
the generated bank and that the bank covers the required momentum
and time ranges.

## Related work

The analytical treatment of particle production induced by gravitational perturbations is developed in [S-matrix-particle-production](https://github.com/stefanobartolomei/S-matrix-particle-production), which contains Bogoliubov coefficients, selection rules, and production kernels for fields of various spins.

## References

### Preheating

- L. Kofman, A. Linde, and A. A. Starobinsky, *Towards the Theory of Reheating After Inflation*, Phys. Rev. D **56** (1997) 3258–3295. [arXiv:hep-ph/9704452](https://arxiv.org/abs/hep-ph/9704452).

### Gravitational waves from preheating

- J.-F. Dufaux, A. Bergman, G. N. Felder, L. Kofman, and J.-P. Uzan, *Theory and Numerics of Gravitational Waves from Preheating after Inflation*, Phys. Rev. D **76** (2007) 123517. [arXiv:0707.0875](https://arxiv.org/abs/0707.0875).
- D. G. Figueroa and F. Torrenti, *Gravitational wave production from preheating: parameter dependence*, JCAP **10** (2017) 057. [arXiv:1707.04533](https://arxiv.org/abs/1707.04533).

### Particle production from gravitational inhomogeneities

- R. Garani, M. Redi, and A. Tesi, *Particle production from inhomogeneities: general metric perturbations*. [arXiv:2502.12249](https://arxiv.org/abs/2502.12249).
- M. Redi and A. Tesi, *Particle Production from Inhomogeneities: the off-shell side of gravitational waves*. [arXiv:2606.28297](https://arxiv.org/abs/2606.28297).

### Software

- Wolfram Research, Inc., *Mathematica*, Version 15.0,
  Champaign, IL (2026).
  [Website](https://www.wolfram.com/mathematica/).
