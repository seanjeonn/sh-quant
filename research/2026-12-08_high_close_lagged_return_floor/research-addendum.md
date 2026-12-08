# Lagged five-bar return floors — qualitative notes

Tracking: #175. Source: #173 and prior comparisons #174 and #168. The byte-exact supervisor `publication.json` is the sole completion record.

## Comparison

The zero-floor baseline and the −1% and +1% variants used the same five-bar window ending one bar before the signal, prior 126-bar highest close, and 96% entry / 95% exit boundaries. The hypothesis was that a positive floor would filter weak prior rebounds and improve mean IS Sharpe.

## Verified observations

The plan checkpoint preceded three successful sequential trials; the IS-only ranking was −1%, zero, then +1%. The stricter floor did not improve on the baseline. The −1% variant was frozen at the selection checkpoint before evaluation. The fixed evaluation returned `reject`: the selected variant lagged same-data buy-and-hold on OOS excess CAGR in both markets and did not improve mean OOS Sharpe over the zero-floor baseline. Runner verification passed with no repair or repeat trials.

Historical OOS was exposed, not an independent holdout. Returns are provider-defined adjusted-price returns, not dividend-reinvested total returns. The current-selected universe does not establish historical point-in-time membership or certify calendar or corporate-action completeness (#13, #28).

## Follow-up

Proposal #176 would compare the fixed +1% floor with one-half and one times the lagged 20-observation standard deviation of five-bar returns, keeping the lag and price boundaries fixed. This tests whether scaling the hurdle to volatility avoids over-filtering in quiet regimes and under-filtering in volatile regimes. It was not run here.

Private lessons SHA-256: `99db7001383f6b68751b1bc668f30ecf99dce4ec7e2fbd4cf45d32392b706f41`.
