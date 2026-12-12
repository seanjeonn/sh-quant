# Staggered dispersion for a five-bar return hurdle

Tracking: #187. Source: #185 following #184 / PR #186. The byte-exact supervisor `publication.json` is the sole completion record; these notes provide qualitative interpretation.

## Preregistered comparison

The baseline estimated sample standard deviation from 20 consecutive five-bar returns. Variant v001 sampled four five-bar returns at five-bar intervals to approximate the baseline history span; v002 sampled twenty at the same intervals to match the baseline observation count. The staggered windows do not overlap between observations. No variant matches both span and count, so an observed difference cannot be attributed to overlap alone.

All three used the same one-bar lag, half-sigma hurdle, and highest-close latch (prior 126 bars; 96% entry and 95% exit). The staggered gates compute sample variance and compare the squared positive return against one quarter of that variance. On continuous valid history, each dispersion window becomes available before the shared price reference. The engine and versioned machine policies were unchanged.

## Verified observations

All three preregistered trials succeeded sequentially. The plan checkpoint preceded trials and the selection checkpoint preceded evaluation. Under `mean_is_sharpe_v1`, v001 ranked first, followed by baseline and then v002. The IS improvement did not carry over: the selected rule's mean OOS Sharpe was lower than baseline, and its OOS CAGR trailed same-data buy-and-hold in both markets. The fixed `sharpe_excess_mdd_v1` policy concluded `reject`; no strategy was adopted.

The OOS period is exposed and shares history with earlier research; it is not independent validation. Provider-adjusted prices are not dividend-reinvested total returns. Current universe membership is not point-in-time, and calendar completeness is not certified (#13, #28). The finite comparison does not establish robustness across estimator phases.

Private lessons SHA-256: `f9404c1d32183a678331134d0da4533bfbb6585171f91176b20b4e4ac8418e11`.

## Deferred next experiment

Proposal #188 compares dispersion endpoint lags of one, three and five bars with four staggered observations; it keeps the numerator lag, sampling stride, hurdle and price latch fixed. This tests whether changing the estimator phase and staleness changes the result without reopening today's selection. No follow-up trials were run.
