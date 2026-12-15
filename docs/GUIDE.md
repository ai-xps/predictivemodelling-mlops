# User / developer guide

This file owns the future operator path and required failure behaviour. These are requirements, not observed API results. No service runs in this folder today. See [SETUP.md](SETUP.md).

## End-to-end path (future)

1. Fill [PROBLEM.md](PROBLEM.md) and pass the data acceptance gate in [DATA_CARD.md](DATA_CARD.md).
2. Ingest a pinned snapshot; run validation; record the report.
3. Fit transforms on training data only; persist the feature version.
4. Train baselines and one candidate; log runs ([experiments/log.md](experiments/log.md)).
5. Evaluate on the correct holdout; keep the final test untouched until selection ([EVALUATION.md](EVALUATION.md)).
6. Register the approved artefact; update [MODEL_CARD.md](MODEL_CARD.md).
7. Serve via the chosen contract (API or batch); reject invalid inputs.
8. Deploy one environment; demonstrate rollback ([OPERATIONS.md](OPERATIONS.md)).
9. Monitor; investigate drift; propose retrain only with human approval.

## Input / output contracts

not chosen. Phase 4 must define a versioned request/response schema or batch I/O contract. Expected behaviour: load a specified model version, apply the same feature pipeline as training, return typed predictions.

## Required failure behaviour (specified, not built)

| Case | Required behaviour |
| --- | --- |
| Invalid input / schema violation | Reject with a diagnosable structured error; do not score. |
| Missing features | Reject; do not silently impute unless the training contract documents that imputation. |
| Type mismatch / out-of-range | Reject or coerce only where the data contract allows; log the rule used. |
| Missing or unloadable model artefact | Fail readiness/health; do not return a silent default prediction. |

## Extension points

Add modules only when they have a real responsibility ([ARCHITECTURE.md](ARCHITECTURE.md)). Do not add a second serving mode, deep learning or Terraform without a decision record and held-out evidence where relevant.

## Error examples

**unverified** — no API exists. When built, document one valid request, one invalid request and the exact error body beside the contract tests.
