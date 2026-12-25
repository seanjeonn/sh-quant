# Highest-close entry hurdle: isolated downside cap

Refs #226 (tracking), #224 (source), #223 and PR #225 (upside comparison), and #227 (deferred follow-up).

The preregistered test asked whether clipping negative five-bar returns at 0.08 in the hurdle estimator, rather than 0.10 (baseline) or 0.125, improved equal-weight US/KR in-sample Sharpe. The upside cap stayed at 0.10. The signed numerator, equal-weight 20-observation window, half-sigma hurdle and highest-close latch were unchanged. The mirrored-cap and upside-only experiments could not isolate this effect.

All three candidates ran once, sequentially, on the supplied frozen snapshot. The IS ranking was `v001` (0.08), `v002` (0.125), then baseline (0.10). Both variants outranked the baseline, so this ranking does not establish a monotonic effect of cap tightness. Under the fixed evaluation policy the conclusion was `defer`, not adoption: the selected variant improved mean OOS Sharpe over baseline but lagged buy-and-hold on OOS excess CAGR in both markets. Historical OOS was jointly computed with IS and is exposed, not independent validation. Results are provider-adjusted price returns rather than dividend-reinvested total returns. Current-selected universe membership and calendar coverage limit inference.

The exact remote plan and selection checkpoints (`791d48f14ecf1ea9f4e4ef2d22a859aff39df1d3` and `08a36f172d907454af536400ada910d30181e4a3`) preceded trials and evaluation, respectively. Runner.verify passed. `publication.json` contains the exact supervisor-rendered completion record and private report and evaluation hashes. Private lessons SHA-256: `77c3f9f264a6f2206b3cbf19a77cb7bbfee2affea5140c54223c4839b5dafed1`. Numeric performance and raw evidence remain private.

Next experiment (#227): with both caps fixed at 0.10, compare 10-, 20- and 40-bar clipped second-moment windows. A longer window may dilute isolated shocks or retain stale stress and delay re-entry. This separates estimator memory from cap size without carrying forward a score-selected cap.
