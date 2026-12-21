# Symmetric lag weights for the capped return hurdle

Tracking: #214. Source: #212 and PR #213. The supervisor-rendered `publication.json` is the sole completion record.

The preregistered hypothesis was that emphasizing the middle of the estimation window would improve equal-market mean IS Sharpe. The baseline weighted twenty lagged five-bar returns equally; v001 doubled weights on lags 6–15; v002 doubled weights on lags 1–5 and 16–20. The two variants have the same average lag and weight concentration. The symmetric magnitude cap, zero target, signed numerator, half-sigma hurdle, and highest-close latch were fixed.

All three frozen-input trials succeeded once, sequentially, with no repairs. The exact plan checkpoint preceded trials and the exact selection checkpoint preceded evaluation. `mean_is_sharpe_v1` ranked v002 (edge-heavy), baseline, then v001 (middle-heavy), contrary to the preregistered hypothesis for this sample. The comparison does not identify which edge contributed to the ordering.

The fixed `sharpe_excess_mdd_v1` policy returned `defer`. The selected rule had negative OOS excess CAGR versus buy-and-hold in both markets, so it did not qualify for acceptance. Its mean OOS Sharpe was higher than the baseline's, so it did not meet the rejection rule. This is not a recommendation to adopt the strategy.

Private report SHA-256: `be4f93ea529583c4c2a60a7f120f75a7bcd3e494829987187a679753e333e117`. Private lessons SHA-256: `77afbf5455b47c2ccbd33c0b2e08e827d34e5634a63a119582c8883a9f4682eb`. `Runner.verify` passed. OOS is exposed and reused, not independent validation. Returns overlap; the current-selected universe is subject to survivorship bias, calendar and corporate-action completeness are not certified, and provider-adjusted prices do not represent dividend-reinvested total returns (#13, #28).

Next experiment (#215): keep lag weights uniform and compare hard clipping with a smooth bounded transform and their equal blend. Matching the small-return leading coefficient and the large-return ceiling isolates the shape of the transition near the cap. No follow-up trials were run.
