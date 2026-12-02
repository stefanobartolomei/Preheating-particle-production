# Preheating and gravitational particle production

## Abstract

We investigate particle production and gravitational sources during
post-inflationary preheating, considering a scalar spectator field
$\chi$ coupled to an oscillating inflaton $\phi$ through the potential

$$
V(\phi,\chi)=\frac12 m_\phi^2\phi^2+\frac12 g^2\phi^2\chi^2.
$$

The oscillating background drives nonadiabatic evolution and parametric
amplification of spectator fluctuations. Within a prescribed-background
treatment, we describe this process using complementary formulations
based on mode functions, Bogoliubov coefficients, and occupation numbers,
and examine the resulting particle spectra, field correlations, and
resonance growth. Backreaction estimates provide diagnostics of the
validity of this approximation.

The amplified fluctuations generate stress-energy correlations that
source gravitational waves and scalar, vector, and tensor metric
perturbations. We investigate their frequency–momentum dependence,
distinguishing the light-like configurations associated with
gravitational-wave emission from the time-like configurations relevant
to particle production induced by gravitational inhomogeneities.
Particular attention is devoted to the treatment of vacuum contributions,
with comparisons between WKB-based subtraction and occupation-number
weighting prescriptions. Numerical studies examine sensitivity to mode
interpolation, time sampling, and integration cutoffs. This framework
connects resonant spectator production to gravitational radiation and
the gravitational excitation of additional particle species, providing
a basis for studying their common origin during preheating.

## Repository content

The repository contains Mathematica notebooks organized by physical
scenario, with numerical checks accompanying the main calculations.

### Physical scenarios

| Scenario | Description | Status |
|---|---|---|
| Quadratic preheating without expansion in the spectator modes | The homogeneous inflaton evolves in a prescribed matter-dominated background. Expansion is neglected in the spectator-mode equations. | Available |
| Quadratic preheating with expansion in the spectator modes | Expansion is included in the spectator-mode dynamics as well as in the homogeneous background evolution. | Planned |

The designation “without expansion” refers specifically to the
spectator-mode approximation. Expansion is retained in the homogeneous
inflaton evolution.

The resonance strength is parametrized by

$$
Q=\frac{g^2\phi_{\mathrm{in}}^2}{4m_\phi^2}.
$$

### Notebook organization

The available scenario is contained in
`Quadratic Preheating no expansion/`.
Its notebook layout also provides the intended organization for
additional scenarios.

| Notebook | Contents |
|---|---|
| `Quadratic Preheating.nb` | Background evolution, spectator dynamics, occupation numbers, field spectra, effective growth rates, backreaction estimates, and gravitational sources. |
| `Generate Mode Bank.nb` | Generation of sampled spectator modes and associated quantities for reuse in spectrum integrations. |
| `numerical checks/Interpolation Order Checks.nb` | Sensitivity of reconstructed modes and calculated spectra to interpolation order. |
| `numerical checks/Time Cutoff Checks.nb` | Dependence of gravitational-wave and perturbation-source spectra on the final integration time. |
| `numerical checks/GW Prescription Comparison.nb` | Comparison of WKB-based subtraction and occupation-number weighting prescriptions for gravitational-wave spectra. |

The numerical checks document sensitivity to computational choices.
The prescription comparison additionally examines methodological
differences in the treatment of vacuum contributions.

Backreaction calculations are diagnostic estimates: the homogeneous
inflaton is not evolved self-consistently with the produced fluctuations.

## Requirements and execution

The notebooks require Wolfram Mathematica and have been tested with
Mathematica 15. Several calculations use parallel kernels.
Compatibility with other versions has not been verified.

1. Download or clone the repository.
2. Select the physical scenario and review its parameters, integration
   limits, sampling grids, and solver settings.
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

## Related work

The analytical framework for particle production induced by
gravitational perturbations is developed in
[S-matrix-particle-production](https://github.com/stefanobartolomei/S-matrix-particle-production).
That repository contains calculations of Bogoliubov coefficients,
selection rules, and production kernels for massive and massless
fields of various spins.

## References

### Preheating

- L. Kofman, A. Linde, and A. A. Starobinsky,
  *Towards the Theory of Reheating After Inflation*,
  Phys. Rev. D **56** (1997) 3258–3295.
  [arXiv:hep-ph/9704452](https://arxiv.org/abs/hep-ph/9704452).

### Gravitational waves from preheating

- J.-F. Dufaux, A. Bergman, G. N. Felder, L. Kofman, and J.-P. Uzan,
  *Theory and Numerics of Gravitational Waves from Preheating
  after Inflation*,
  Phys. Rev. D **76** (2007) 123517.
  [arXiv:0707.0875](https://arxiv.org/abs/0707.0875).

- D. G. Figueroa and F. Torrenti,
  *Gravitational wave production from preheating: parameter dependence*,
  JCAP **10** (2017) 057.
  [arXiv:1707.04533](https://arxiv.org/abs/1707.04533).

### Particle production from gravitational inhomogeneities

- R. Garani, M. Redi, and A. Tesi,
  *Particle production from inhomogeneities: general metric perturbations*.
  [arXiv:2502.12249](https://arxiv.org/abs/2502.12249).

- M. Redi and A. Tesi,
  *Particle Production from Inhomogeneities: the off-shell side
  of gravitational waves*.
  [arXiv:2606.28297](https://arxiv.org/abs/2606.28297).

### Software

- Wolfram Research, Inc., *Mathematica*, Version 15.0,
  Champaign, IL (2026).
  [Website](https://www.wolfram.com/mathematica/).
