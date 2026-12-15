# 03 — Discrimination, calibration, decision utility

## Plain picture

Discrimination: can scores rank positives above negatives? Calibration: do probabilities match frequencies? Utility: given costs, which threshold should trigger action?

## When this holds

Probabilistic scores are used for decisions, or stakeholders will treat a score as a probability.

## Numeric sketch (illustration, not a result from this project)

S100 reliability table in [SKETCHES.md](SKETCHES.md): ranks all 10 positives in the top 15 (strong discrimination) while the ~0.8 bin has 3/20 events (poor calibration). If a false negative costs 9× a false positive, threshold 0.5 is not justified by default.

## Usual trap

Quoting AUC alone, or deploying with threshold 0.5 “because it is standard”.

## Sibling practice

Claim-support lab reports Brier-style thinking separately from agreement; do not confuse those metrics with this project’s future model metrics.

## Phase that must demonstrate it

Phase 2. **specified, not built.**
