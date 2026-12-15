# ADR 0003 — Stack not chosen

## Decision

Treat pandas, NumPy and scikit-learn as starting candidates for a local-first path. Do not select Polars, XGBoost, LightGBM, PySpark, Evidently, FastAPI versus batch, or a specific AWS service yet. MLflow is the candidate experiment tracker and is not installed. Deep learning needs held-out evidence. Do not add Terraform solely for the CV.

## Alternatives

- Freeze a full platform stack (feature store, K8s, multi-cloud) before a baseline works.
- Commit now to FastAPI and a named AWS service.

## Why

The brief requires tools that make the lifecycle understandable. Workload, cost and serving mode are unknown until Phase 0. Premature stack choices create unused complexity.

## Consequences

[SETUP.md](../SETUP.md) documents rules, not installs. New ADRs record each later selection. Complexity must earn its place on the same holdout as the baselines.

## Revisit when

Phase 0 defines workload and serving mode; Phase 2 shows whether a stronger model beats baselines; Phase 5 compares AWS options with cost evidence.

## Status

Accepted.
