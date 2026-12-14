# Phase-pooled dispersion at a fixed mean endpoint age

Tracking: #193. Source: #191 following #190 / PR #192. The byte-exact supervisor `publication.json` is the sole completion record.

## Preregistered comparison

The single-phase baseline uses lag three. v001 averages sample variance over lags two through four; v002 averages over lags one through five. All use the same four five-bar returns per phase, one-bar numerator lag, half-sigma hurdle and prior-126-bar highest-close latch (96% entry, 95% exit). The symmetric phase sets fix mean endpoint age, not the spread of endpoint ages; returns overlap across phases.

## Verified observations

All three preregistered trials succeeded sequentially, with the plan checkpoint before trials and the selection checkpoint before evaluation. The IS ranking was v002, baseline, then v001: pooling more phases did not monotonically improve the preregistered objective. The selected v002 had positive OOS Sharpe in both markets but trailed the same-data buy-and-hold benchmark on OOS CAGR in both. The fixed policy concluded `reject`; no strategy was adopted.

OOS was exposed, not independent validation. Provider-adjusted prices are not dividend-reinvested total returns. The current universe is not point-in-time and calendar completeness is not certified (#13, #28).

Private lessons SHA-256: `fbb4d16c73039bf2c2c0ac97ac3b299ad6294f0299cf5241a6c0a8e7bfad3c0e`.

## Deferred experiment

#194 proposes equal, center-weighted and edge-heavy symmetric variance weights over the same five phases, to isolate phase weighting from phase support and mean endpoint age. No follow-up trials were run.
