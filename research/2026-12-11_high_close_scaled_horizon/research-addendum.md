# Lagged return horizon at a fixed half-sigma hurdle

Tracking: #184. Source: #182 and prior comparison #181 / PR #183. The byte-exact supervisor `publication.json` is the sole completion record.

## Preregistered comparison

Compared five bars (baseline), three bars, and ten bars. Each rule compared its one-bar-lagged return with half the trailing 20-observation dispersion of returns at the same horizon, also lagged one bar. The prior 126-bar highest-close reference and the 96% entry and 95% exit boundaries were unchanged.

## Verified observations

All three sequential trials succeeded. Under `mean_is_sharpe_v1`, the three-bar variant ranked first, followed by the ten-bar variant and the five-bar baseline. Selection was checkpointed before evaluation. The three-bar variant had positive OOS Sharpe in both markets and higher mean OOS Sharpe than the baseline, but its OOS CAGR trailed same-data buy-and-hold in both markets. The fixed policy `sharpe_excess_mdd_v1` returned `defer`; no rule was adopted.

OOS was exposed and is not independent validation. Return observations overlap, and the extent of overlap and signal warmup change with the horizon. Provider-adjusted prices are not dividend-reinvested total returns. The current thematic universe is not point-in-time, and calendar completeness is not certified (#13, #28).

Private lessons SHA-256: `8a2853fb65e7acce3bea23bafd58f432d9cb613c7b95f302a3c5748aab909b92`.

## Deferred next experiment

Proposal #185 fixes the five-bar signal and compares overlapping dispersion with staggered estimates from non-overlapping five-bar increments. Comparing one window that approximately matches historical span and another that matches observation count helps reveal sensitivity to those choices. No follow-up trials were run in this set.
