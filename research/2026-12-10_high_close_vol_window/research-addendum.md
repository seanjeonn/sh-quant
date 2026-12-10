# Volatility estimation window — qualitative notes

Tracking: #181. Source: #179 and prior comparison #178 / PR #180. The byte-exact supervisor `publication.json` is the sole completion record.

## Preregistered comparison

Compared 20 observations (baseline) with 10 and 40 observations. Each rule used a half-sigma entry hurdle on the one-bar-lagged five-bar return. The prior 126-bar highest-close reference and the 96% entry and 95% exit boundaries were held constant. The comparison tested faster adaptation versus a smoother volatility estimate, not volatility scaling versus a fixed return floor.

## Verified observations

Three sequential trials succeeded with no repairs or reruns after the plan checkpoint. Under `mean_is_sharpe_v1`, the 10-observation variant ranked first, followed by the 40-observation variant and the baseline. Selection was checkpointed before evaluation. Under `sharpe_excess_mdd_v1`, the selected rule had positive OOS Sharpe in both markets but lagged same-data buy-and-hold on CAGR in both and had lower mean OOS Sharpe than the baseline. The fixed policy returned `reject`. Runner verification passed. The IS ranking did not carry over to the selected-versus-baseline OOS Sharpe comparison.

OOS was exposed and is not independent validation. The returns used in the volatility estimate overlap. Provider-adjusted prices do not represent dividend-reinvested total return; the current-selected universe has survivorship bias, and calendar completeness is not certified (#13, #28).

Private lessons SHA-256: `f9a1f412e313582c13680fbe829567917403083864c379bfd2cc51fdc3d712f3`.

## Deferred next experiment

Proposal #182 compares three-, five-, and ten-bar lagged returns at a fixed 20-observation dispersion window and a fixed half-sigma multiplier, scaling each return by dispersion at its own horizon. This separates return-horizon sensitivity from volatility-window sensitivity. It was not run in this set.
