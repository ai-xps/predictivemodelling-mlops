# 10 — Causal versus predictive inference

## Plain picture

A predictive model forecasts an outcome from features available at prediction time. A causal claim answers what would change if we intervened. Good prediction is not a licence to intervene.

## When this holds

Features include consequences of the outcome, or stakeholders want “what should we do?” from a forecasting model.

## Numeric sketch (illustration, not a result from this project)

Feature “same-day fulfilment count” correlates with demand but is only known after the day starts — unavailable at true prediction time (leakage / invalid for the decision). Even a valid predictor (for example day-of-week) does not prove that changing a policy causes demand to move.

## Usual trap

Shipping a predictive score as an action recommendation without a causal design.

## Sibling practice

Platform Bayesian teaching module: posterior over evidence is not clinical causation. SAFETY non-use rules.

## Phase that must demonstrate it

Phase 0 prediction-time boundary. **specified, not built.** No causal claim is made in this project.
