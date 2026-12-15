# Symmetric weighting of phase-pooled return variance

Tracking: #196. Source: #194 following #193 / PR #195. The supervisor-rendered `publication.json` is the sole completion record.

## Preregistered comparison

The baseline weights five phases equally. v001 uses center-heavy weights (1, 2, 3, 2, 1); v002 uses edge-heavy weights (3, 2, 1, 2, 3). Each normalizes by its total weight. All candidates use the same four lagged five-bar returns per phase, the same half-sigma hurdle for a positive one-bar-lagged return, and the same prior-126-bar highest-close latch (96% entry, 95% exit). Symmetric weights preserve mean endpoint age, not the influence of individual endpoints. The underlying return windows overlap across phases.

## Verified observations

Three sequential preregistered trials succeeded with no repairs. The plan checkpoint preceded all trials, and the IS selection checkpoint preceded evaluation. The IS ranking was equal-weight baseline, edge-heavy v002, then center-heavy v001. Center weighting did not improve the preregistered criterion. The selected baseline trailed same-data buy-and-hold on OOS CAGR in both markets. The fixed policy returned `reject`; no candidate was adopted.

OOS was exposed, not independent validation. Provider-adjusted prices are not dividend-reinvested total returns. The fixed current universe is not point-in-time, and calendar completeness is not certified (#13, #28).

Private lessons SHA-256: `b01f72d921260bee556745f36c47c574371fae1749145555e615873a2334949d`.

## Deferred experiment

#197 compares full variance, downside semivariance, and a fifty-fifty blend using the same return samples, equal phase weights, hurdle and latch. The comparison isolates whether penalizing upside dispersion suppresses legitimate entries. No follow-up trials were run.
