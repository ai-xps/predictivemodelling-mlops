# Problem and data brief

This file owns the empty problem brief. Every field below is **not chosen**. Demand estimation is a candidate class of problem, not a selected task. Fill this in Phase 0 before any algorithm. See [adr/0002-problem-before-model.md](adr/0002-problem-before-model.md).

## Decision context

| Field | Value |
| --- | --- |
| Intended user | not chosen |
| Decision the prediction informs | not chosen |
| Unit of analysis | not chosen |
| Prediction target | not chosen |
| Prediction horizon | not chosen |
| Prediction time (when features must be available) | not chosen |
| Intended use | Portfolio demonstration of one supervised lifecycle on public or synthetic data. Not for real-world decisions. |
| Explicit non-use | See [SAFETY.md](../SAFETY.md) |

## Candidate class (not selected)

A non-personal tabular forecasting or regression problem, such as demand estimation, is a suitable first candidate class because temporal validation, changing distributions and operational monitoring are concrete. Final dataset selection requires the acceptance gate in [DATA_CARD.md](DATA_CARD.md).

## Prediction-time boundary

not chosen. Phase 0 must list features that would leak future information and exclude them from the training contract.

## Success measures

not chosen. Metric names and denominators will live in [EVALUATION.md](EVALUATION.md) after the task is defined. Do not invent accuracy, latency or cost targets here.
