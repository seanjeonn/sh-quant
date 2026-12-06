# Highest-close return gate horizons — qualitative notes

Tracking: #169. Source: #167 and prior five-bar threshold comparison #168. The completion record is the separate, byte-exact supervisor-rendered `publication.json`; these notes do not replace it.

## Bounded comparison

We tested whether nonnegative 10- or 20-bar adjusted-close returns screen out short-lived rebounds better than a nonnegative five-bar return. All candidates used the same prior 126-bar highest-close reference, 96% entry boundary, 95% exit boundary and unchanged next-bar execution. Only the entry gate's return horizon varied. Previously covered backlog families were not rerun.

The plan checkpoint preceded all three successful sequential trials. The selection checkpoint preceded evaluation. `mean_is_sharpe_v1` ranked the five-bar baseline first, followed by 10 bars and then 20 bars. Neither longer horizon improved the preregistered IS objective. `sharpe_excess_mdd_v1` returned `reject`: the selected baseline lagged same-data buy-and-hold on OOS excess CAGR in both markets, and its mean OOS Sharpe matched the baseline by construction. Runner verification passed without trial reruns or repairs.

The public plan and selection descriptors bind the private artifacts by hash. The supervisor publication descriptor binds the private report and evaluation. Private lessons SHA-256: `ec7f9e5724b55dc70792862de96409e5f506847fad472b4faf536e8b9f9944e8`.

## Limits and follow-up

Historical OOS was exposed and reused, not independent validation. The comparison uses provider-defined adjusted-price returns, not dividend-reinvested total returns. The current-selected universe is not point-in-time membership, and calendar and corporate-action completeness are not certified (#13, #28).

Follow-up #170 would hold the five-bar horizon and zero floor fixed, then compare ending the return window on the signal bar versus one or two bars earlier. This separates strength already present before entry from a return gate that passes because of the signal bar itself. It was not run in this set.
