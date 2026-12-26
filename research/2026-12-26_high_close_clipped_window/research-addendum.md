# Highest-close entry hurdle: clipped second-moment window

Tracking: #229. Source: #227, from #226 / PR #228. Follow-up: #230.

The preregistered test asked whether a 40-bar window for the equal-weight clipped zero-target second moment improved mean US/KR in-sample Sharpe versus 20 bars (baseline) and 10 bars. Only the window changed. Symmetric return caps, the signed five-bar numerator, one-bar lag, half-sigma hurdle, and highest-close entry and exit stayed fixed. The prior downside-cap set did not vary window length, and #181 used a different estimator.

Three candidates ran successfully, once each and sequentially, on the supervisor-frozen snapshot. The IS-only ranking was 10 bars, 20 bars, then 40 bars; the preregistered 40-bar hypothesis was not supported by this comparison. The fixed evaluation returned `defer`, not adoption. The selected 10-bar variant improved mean OOS Sharpe over baseline, but lagged same-data buy-and-hold on OOS excess CAGR in both markets and had worse mean OOS maximum drawdown than baseline.

The exact remote plan checkpoint `e4290e2d32518759b5c24007a615397112ec8951` preceded all trials, and selection checkpoint `c442c96bb48a8ec430beb3e593641b06ad659f19` preceded evaluation. Runner.verify passed. Private lessons SHA-256: `e20bdd5239d9046abb45f5f8c68def0da90448b821ef51e7bbec0f7c739cea71`. `publication.json` is the exact supervisor-rendered completion record; raw data and numerical performance remain private.

OOS was jointly computed with IS and reused across prior experiments; it is exposed, not independent validation. Overlapping five-bar returns, current-selected membership, and uncertified calendar completeness limit inference. Toss provider-adjusted price returns are not dividend-reinvested total returns.

Next experiment (#230): compare a fixed 20-bar equal-weight estimator with EMA spans 20 and 39, keeping the caps and trading rule unchanged. Span 20 roughly matches mean lag without the abrupt rolling cutoff; span 39 tests a longer decaying tail. Neither was run in this set.
