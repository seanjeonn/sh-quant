# Phase-pooled downside semivariance

Tracking: #199. Source: #197, following #196 / PR #198. The byte-exact supervisor-rendered `publication.json` is the sole completion record.

## Preregistered comparison

The baseline uses full variance centered within each of five equally weighted phases. v001 replaces it with the mean of squared negative returns about zero, counting nonnegative returns as zero contributions in the fixed denominator. v002 averages the two variance estimates before applying the hurdle. All three use the same four lagged five-bar returns per phase, positive one-bar-lagged numerator, half-sigma multiplier and prior-126-bar highest-close latch (96% entry, 95% exit).

## Verified observations

All three preregistered trials succeeded sequentially without repairs. The exact plan checkpoint preceded trials, and the exact selection checkpoint preceded evaluation. The IS ranking was downside-only v001, full-variance baseline, then the blend v002.

On exposed OOS, v001 had higher mean Sharpe than the baseline, but trailed same-data buy-and-hold in both markets and had worse mean drawdown than the baseline. The fixed policy returned `defer`; no candidate was adopted.

This comparison changes centering and scale as well as direction; it does not isolate a downside effect. OOS was exposed and is not independent validation. Adjusted-price returns are not dividend-reinvested total returns. The current universe is not point-in-time, and calendar completeness is not certified (#13, #28).

Private lessons SHA-256: `7166d5e6958d97d23b4083817cbac3911616ebccd806e81a1dc8a244d4e6b1cb`.

## Deferred experiment

#200 proposes comparing a full second moment about zero with twice the downside and twice the upside second moments, at the same entry latch and on the same return samples. This holds the target fixed and matches expected scale under symmetry. No follow-up trials were run.
