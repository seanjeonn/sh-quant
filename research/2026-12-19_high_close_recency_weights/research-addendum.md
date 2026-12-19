# Recency weighting of capped five-bar returns

Tracking: #208. Preregistered comparison: #206, following PR #207. The supervisor-rendered `publication.json` is the sole completion record; this addendum does not replace it.

The study tested whether giving newer observations more weight improves the risk hurdle for entering a near-high position. The equal-weight baseline and the two linear schedules (oldest-to-newest weights of 1:2 and 1:3) used the same symmetric 10% cap, zero target, twenty lagged five-bar returns, uncapped numerator, and price latch. The cap was held fixed by design, not chosen from this set's scores.

All three preregistered trials succeeded without repairs. The IS-only ranking was `v002` (1:3), `v001` (1:2), then the baseline. On exposed OOS, the selected variant had positive Sharpe but negative excess CAGR versus buy-and-hold in each market. The fixed evaluation policy returned `defer`; no strategy was adopted. These results compare only the preregistered schedules, not an optimum.

The repeatedly exposed OOS is not independent validation. Five-bar returns overlap, the fixed current universe remains subject to survivorship bias, and provider-adjusted price returns are not dividend-reinvested total returns (#13, #28). Private report SHA-256: `d0de33df4d6a8a17f5f2fc81df932e05ebd4949a7984d5e56bb84f8969827bff`. Private lessons SHA-256: `028a15e5f06fcb88adaef4224a0c4c39d01bb1ee34eadff1344f9ca9c27c149b`.

Next experiment (#209): reverse the same linear schedules to 2:1 and 3:1, versus equal weighting. This holds weight concentration fixed while changing the direction of time weighting, testing whether retaining the influence of older capped shocks delays valid entries. No follow-up trials were run.
