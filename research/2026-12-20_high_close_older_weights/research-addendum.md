# Older weighting of capped five-bar returns

Tracking: #211. Follow-up to #209 and PR #210. The supervisor-rendered `publication.json` is the sole completion record.

The comparison held the symmetric cap, twenty lagged five-bar returns, zero target, uncapped numerator, half-sigma hurdle, and highest-close latch fixed. All three preregistered trials succeeded without repairs. The IS-only ranking was equal weights (baseline), then 3:1, then 2:1 (oldest to newest). Both older-heavy variants ranked below the baseline; the experiment did not establish that delayed entries caused the difference.

The fixed evaluation policy returned `reject`. The selected baseline had positive Sharpe but negative excess CAGR versus buy-and-hold in both markets on exposed OOS. OOS is not independent validation. The five-bar returns overlap, the fixed current universe is subject to survivorship bias, and provider-adjusted price returns are not dividend-reinvested total returns (#13, #28).

Private report SHA-256: `583a159138a5d0c539b072dd984232e2d679a8ffdcd29b751203d3b564235ab3`. Private lessons SHA-256: `1f8e2a58bd4ccf75cc1a28beb3757801d1f5393401989838d1f5697e119ea462`.

Next experiment (#212): compare equal, center-heavy, and edge-heavy weights on the same twenty capped observations. The two symmetric schedules preserve mean lag and weight concentration, isolating whether placing more weight in the middle of the window helps. No follow-up trials were run.
