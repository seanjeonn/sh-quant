# Volatility-scaled lagged return floors — qualitative notes

Tracking: #178. Source: #176 and prior comparison #175 / PR #177. The byte-exact supervisor `publication.json` is the sole completion record.

## Preregistered comparison

The control used a fixed +1% floor on the five-bar return ending one bar before the signal. The two variants used one-half and one times the lagged standard deviation of the last 20 five-bar returns. The prior 126-bar highest close and 96% entry / 95% exit ratios were fixed; the return floor applied only at entry. The hypothesis was that a volatility-scaled floor could improve mean IS Sharpe over the fixed positive floor by adapting to quiet and volatile regimes. The comparison does not test either scaled rule against the previously selected negative floor.

## Verified observations

The plan checkpoint preceded three successful sequential trials, with no repairs or reruns. The fixed positive floor ranked first under `mean_is_sharpe_v1`, ahead of half sigma and then one sigma. Neither adaptive rule improved the IS objective. The baseline was frozen at the selection checkpoint before evaluation. Under `sharpe_excess_mdd_v1`, the baseline had positive OOS Sharpe in both markets but lagged same-data buy-and-hold on excess CAGR in both. Since the selected rule was the baseline itself, it had no Sharpe improvement over the baseline. The fixed evaluation returned `reject`. Runner verification passed.

Historical OOS was exposed, not an independent holdout. The five-bar returns in the volatility window overlap. The provider's adjusted-price return is not dividend-reinvested total return, and the current-selected universe does not certify point-in-time membership, calendar completeness or corporate actions (#13, #28). The results apply to the preregistered candidates, not to volatility scaling in general.

Private lessons SHA-256: `08e08876c5d10773bac55f50b086aeae4a06ce3c878a9e41fce29568d2e1009d`.

## Deferred next experiment

Proposal #179 holds the lagged return hurdle at half sigma and compares 10, 20 and 40 observations in the volatility estimate. This isolates faster adaptation versus greater smoothing without changing the multiplier or entry/exit rules. The follow-up was not run here.
