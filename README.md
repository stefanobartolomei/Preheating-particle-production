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

### Quadratic preheating without expansion in the spectator modes

In the current scenario, the homogeneous inflaton evolves in a prescribed matter-dominated background. Expansion is neglected in the spectator-mode dynamics.

The designation “no expansion” therefore refers specifically to the spectator-mode approximation; expansion is retained in the homogeneous inflaton evolution.

This scenario includes:

- Inflaton evolution and the transition between resonance regimes.
- Spectator mode functions, occupation numbers, and effective growth rates.
- Particle-number and field power spectra.
- Backreaction estimates used to assess the prescribed-background approximation.
- Gravitational-wave production and estimates of the present-day GW spectrum.
- Source spectra for scalar, vector, and tensor metric perturbations.
- Numerical studies of interpolation order, integration-time cutoff, and GW-spectrum prescriptions.

An extension including expansion in the spectator-mode dynamics is planned as a separate scenario.

## Notebook contents

Within the current scenario folder:

| Notebook | Purpose |
| --- | --- |
| `Quadratic Preheating.nb` | Main calculation of the background, spectator dynamics, particle spectra, backreaction estimates, and gravitational sources. |
| `Generate Mode Bank.nb` | Precomputes spectator modes and associated quantities for reuse in the spectrum integrals. |
| `numerical checks/Interpolation Order Checks.nb` | Compares interpolation orders and their effect on reconstructed modes and GW spectra. |
| `numerical checks/Time Cutoff Checks.nb` | Examines the dependence of GW and perturbation-source spectra on the final integration time. |
| `numerical checks/GW Prescription Comparison.nb` | Compares WKB-based subtraction and occupation-number weighting prescriptions for the GW spectrum. |

The numerical checks document sensitivity to computational choices. The prescription comparison also examines methodological choices in treating the vacuum contribution.

## Requirements and use

The notebooks require Wolfram Mathematica. Several calculations use parallel kernels.

1. Review the physical parameters, integration limits, and numerical settings in the relevant notebooks.
2. Generate the mode bank required by the calculation using `Generate Mode Bank.nb`.
3. Evaluate the main notebook in order, loading the appropriate bank where indicated.
4. Run the numerical checks with matching background parameters, bank contents, and file paths.

Generated `.mx` files are computational caches. Regenerate the relevant data when changing parameters, sampling grids, or subtraction prescriptions.

The backreaction calculations are diagnostic estimates; the homogeneous inflaton is not evolved self-consistently with the produced fluctuations.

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

### Generated data

Some sections load previously saved `.mx` results when those files
exist. After changing a calculation, move aside its affected cache
files before rerunning, so that older results are not silently reused.

Regenerate the mode bank when changing the background, mode equations,
initial conditions, or sampling grids. Changes only to subsequent
spectrum calculations may require recomputing those results without
regenerating the bank.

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
