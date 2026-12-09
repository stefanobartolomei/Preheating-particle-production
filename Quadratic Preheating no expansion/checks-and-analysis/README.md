# Checks and analysis

## Overview

This folder contains complementary numerical studies of quadratic
preheating without expansion in the spectator modes. The calculations
investigate the robustness of the results against numerical choices,
including momentum interpolation, time integration and momentum
cutoffs, as well as different prescriptions for the treatment of
vacuum contributions.

Additional analyses examine the evolution and stabilization of the
spectator particle number density.

## Notebook organization

| Notebook | Contents |
|---|---|
| `Generate_Bank_checks.nb` | Generation of the common spectator-mode bank and associated quantities used in the numerical studies. |
| `Time_cutoff.nb` | Dependence of gravitational-wave and scalar, vector, and tensor perturbation-source spectra on the final integration time. |
| `Momentum_cutoff.nb` | Sensitivity of the raw and vacuum-subtracted spectra to the upper cutoff of the internal momentum integration. |
| `Subtraction_prescriptions.nb` | Comparison between different prescriptions for the treatment of vacuum contributions, including mode subtraction, spectrum subtraction, and occupation-number weighting. |
| `Interpolation_order.nb` | Dependence of the reconstructed spectator modes and gravitational-wave spectrum on the order of momentum interpolation. |
| `Production_number_density.nb` | Time evolution and stabilization of the spectator occupation-number spectrum and integrated particle number density. |

## Error estimation

The numerical studies include quantitative estimates of the deviations
between the calculated spectra and their corresponding reference
results.

The comparisons employ complementary diagnostics:

- Pointwise relative deviations across the momentum range.
- Relative $L^2$ differences between spectra.
- Maximum absolute deviations normalized to the peak of the reference spectrum.
- Relative differences in the integrated particle number density,
  where applicable.

For convergence studies, the reference results are obtained using
more refined numerical settings or extended integration ranges.

Differences between vacuum-subtraction prescriptions should instead
be interpreted as methodological differences rather than numerical
errors.

The resulting spectra and error estimates are visualized and exported
in PNG and PDF formats.

## Getting started

The notebooks require Wolfram Mathematica (tested with
Mathematica 15).

1. Review the physical parameters, sampling grids, and integration
   limits.
2. Evaluate `Generate_Bank_checks.nb` to generate the common
   mode bank.
3. Evaluate the selected analysis notebook, ensuring consistency
   between its parameters and those used to generate the mode bank.
4. Examine the resulting spectra, quantitative error estimates,
   and exported figures.

Since the studies involve repeated spectrum integrations,
the calculations can be computationally expensive. Regenerate the
mode bank whenever the physical parameters or its numerical
sampling are modified.
