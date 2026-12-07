# Highest-close return gate endpoints — qualitative notes

Tracking: #172. Source: #170 and prior horizon comparison #171. The separate, byte-exact `publication.json` is the sole completion record.

## Comparison and result

We tested whether requiring positive or flat five-bar returns before the signal bar screens entries that depend on the signal bar alone. The three candidates ended the same five-bar window on the signal bar, one bar earlier, or two bars earlier. The prior 126-bar highest-close reference and 96% entry / 95% exit boundaries were fixed, as were the zero return floor and next-bar execution.

The plan checkpoint preceded all three successful sequential trials. The IS-only `mean_is_sharpe_v1` ranking was same-bar baseline, one-bar lag, then two-bar lag; neither lag improved on the baseline. The selection checkpoint preceded evaluation. `sharpe_excess_mdd_v1` returned `reject`: the selected baseline trailed same-data buy-and-hold in both markets on OOS excess CAGR, and its mean OOS Sharpe matched the baseline by construction. Runner verification passed with no repairs or repeat trials.

## Limits and follow-up

Historical OOS was exposed, not independent validation. Returns are provider-defined adjusted-price returns, not dividend-reinvested total returns. The current-selected universe is not historical point-in-time membership; calendar and corporate-action completeness are not certified (#13, #28).

Follow-up #173 would compare return floors of −1%, 0%, and +1% at a fixed one-bar lag, keeping the horizon and price boundaries unchanged. This isolates return magnitude from timing. It was not run in this set.

Private lessons SHA-256: `adeed395918ad06771dbc27dd4ee0f2c291940fef61d0311108db589ca7ebafc`.
