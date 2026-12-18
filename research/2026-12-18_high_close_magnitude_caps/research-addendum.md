# Symmetric return caps for the zero-target second moment

Tracking: #205. Motivation: #203, following #202 / PR #204. The supervisor-rendered `publication.json` is the sole completion record.

The three preregistered candidates held the near-high price latch, uncapped lagged numerator, half-sigma hurdle, and twenty lagged five-bar return samples fixed. The baseline used the full uncapped second moment about zero; v001 and v002 capped the magnitude of denominator samples at 5% and 10%, respectively, before squaring. The caps test whether isolated large returns suppress subsequent entries, without changing the direction or threshold multiplier.

All three trials succeeded sequentially without repairs. The plan checkpoint preceded trials and the IS selection checkpoint preceded evaluation. The IS ranking was v001, uncapped baseline, then v002. On exposed OOS, v001 had lower mean Sharpe than the baseline and lagged buy-and-hold in both markets. The fixed policy returned `reject`; no candidate was adopted. The two cap levels did not produce a consistent IS improvement over the baseline.

The reused OOS is not independent validation. Provider-adjusted price returns are not dividend-reinvested total returns; overlapping return samples, the current fixed thematic universe, and uncertified calendar completeness limit interpretation (#13, #28). Private lessons SHA-256: `41188ba337d85aa004e68818d96ff9e6f8d79e097eb90dafce620cf47b0dcb9c`.

Next experiment: #206 proposes two linear recency weight schedules versus equal weights under a fixed 10% cap, to test whether the effect of older shocks should fade gradually. This cap is a fixed experimental control, not a choice based on today's scores. No follow-up trials were run.
