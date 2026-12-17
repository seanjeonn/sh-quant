# Directional second moments at a common zero target

Tracking: #202. Motivation: #200, following #199 / PR #201. The supervisor-rendered `publication.json` is the sole completion record.

The three preregistered candidates held the near-high price latch, lagged numerator, half-sigma hurdle, and twenty lagged five-bar return observations fixed. The baseline used the full second moment about zero; v001 doubled the downside moment and v002 doubled the upside moment. All three kept the same denominator. Doubling matches the full moment's expected scale only under symmetry, not necessarily in the observed samples.

All three trials succeeded sequentially without repairs. The plan checkpoint preceded trials and the IS selection checkpoint preceded evaluation. The IS ranking was downside v001, full-moment baseline, then upside v002. On exposed OOS, v001 had higher mean Sharpe than the baseline but lagged buy-and-hold in both markets. The fixed policy returned `defer`; no candidate was adopted.

The reused OOS is not independent validation. Provider-adjusted price returns are not dividend-reinvested total returns, and the fixed current universe and uncertified calendar completeness remain limitations (#13, #28). Private lessons SHA-256: `66cf71feed8e0682c31193373cda2de89448a73349afe767aa31c3d8eb27e765`.

Next experiment: #203 compares an uncapped full zero-target moment with two fixed magnitude caps while leaving the numerator and latch unchanged. This would test whether extreme returns dominate the hurdle independently of their direction. No follow-up trial was run.
