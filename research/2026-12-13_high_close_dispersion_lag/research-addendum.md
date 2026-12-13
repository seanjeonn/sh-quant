# Dispersion endpoint lag: research notes

Tracking: #190. Source: #188 following #187 / PR #189. The byte-exact supervisor `publication.json` is the sole completion record.

## Preregistered comparison

The baseline used a one-bar dispersion endpoint lag. Variants v001 and v002 used three and five bars, respectively. All three used four non-overlapping five-bar returns, a one-bar numerator lag, a half-sigma entry hurdle, and the same prior-126-bar highest-close latch (96% entry, 95% exit). Shifting the estimator endpoint changes both its phase and staleness, so the experiment cannot identify those effects separately.

## Verified observations

All three preregistered trials succeeded sequentially. The plan checkpoint preceded trials and the selection checkpoint preceded evaluation. Under `mean_is_sharpe_v1`, the baseline ranked first, followed by v001 and then v002. Neither delayed estimator improved the preregistered IS objective. The selected baseline had positive OOS Sharpe in both markets, but its OOS CAGR trailed the same-data buy-and-hold benchmark in both. The fixed `sharpe_excess_mdd_v1` policy concluded `reject`; no strategy was adopted.

OOS was exposed and is not independent validation. Provider-adjusted prices are not dividend-reinvested total returns. Current universe membership is not point-in-time, and calendar completeness is not certified (#13, #28).

Private lessons SHA-256: `4df4cce76df9f660adf1ec4cae646452c0c394c2aa4ab01df41cd27636e2fbc8`.

## Deferred experiment

#191 proposes comparing single-phase variance at lag three against mean variance pooled over lags two through four and lags one through five. Holding the central endpoint fixed tests whether pooling phases helps without moving their average age. No follow-up trials were run.
