# Implementation phases and gates

This file owns Phases 0–7 and their exit gates. Every box stays open. Completing a phase requires a runnable or inspectable artefact. Reading alone does not complete a phase. Study notes in [study/](study/) do not complete a phase.

## Phase 0 — Problem framing and architecture

- [ ] Write the problem brief: user, decision, unit, target, horizon and intended use ([PROBLEM.md](PROBLEM.md)).
- [ ] Select and document the dataset after the data acceptance gate ([DATA_CARD.md](DATA_CARD.md)).
- [ ] Define the prediction-time boundary and identify leaking features.
- [ ] Choose the primary serving mode and an initial workload assumption.
- [ ] Write the first architecture diagram and decision records for data, model, tracking and serving.

**Exit gate:** another engineer can explain what is predicted, when, for whom, using which permitted data, and how success will be measured.

## Phase 1 — Reliable data and feature pipeline

- [ ] Repeatable ingestion with pinned source/version and checksum where possible.
- [ ] Schema, type, range, missingness, duplicate and target-quality checks.
- [ ] Train/validation/test splitting before model selection; temporal or grouped when appropriate.
- [ ] Transformations as reusable pipeline components fitted only on training data.
- [ ] Tests for leakage, invalid inputs, missing values and train/inference feature consistency.

**Exit gate:** a clean run recreates preparation and split without notebook state; assumptions and limitations are recorded.

## Phase 2 — Baseline modelling and statistical evaluation

- [ ] Naïve or simple baseline and a regularised statistical baseline.
- [ ] One justified candidate; compare on identical validation data.
- [ ] Metrics that match the decision context; define each metric and denominator.
- [ ] Residuals or class-specific errors, calibration when probabilities exist, uncertainty, relevant slices.
- [ ] Decision thresholds from an explicit cost/error trade-off (not default 0.5).
- [ ] Preserve the final test set for one controlled assessment after selection.

**Exit gate:** a reproducible report explains whether the candidate beats the baseline, where it fails, uncertainty, and what the model must not be used for. No performance result is pre-assumed.

## Phase 3 — Experiment tracking and model lifecycle

- [ ] Record run ID, commit, dataset version/hash, feature version, parameters, seeds, library versions, hardware.
- [ ] Store artefacts and metric reports with stable identifiers.
- [ ] Explicit states: candidate, validated, approved, deployed, retired.
- [ ] Model card with intended use, data, evaluation design, limitations, subgroups, owner/review.
- [ ] Demonstrate that a previous model version can be loaded and reproduced.

**Exit gate:** a reviewer can identify exactly which data, code and configuration produced a model and why it was selected.

## Phase 4 — Inference service and release engineering

- [ ] Versioned request/response or batch I/O contract.
- [ ] Preprocessing and inference use the intended feature definitions.
- [ ] Tests: valid, invalid, missing features, type mismatch, out-of-range, model-load failure.
- [ ] Container or reproducible batch environment.
- [ ] CI: format, static checks, unit, integration, inference smoke.
- [ ] Health/readiness and structured error handling.
- [ ] Document model-version selection and compatibility rules.

**Exit gate:** inference runs from a clean environment on a selected artefact and rejects invalid requests predictably.

## Phase 5 — Controlled deployment

- [ ] Compare AWS options on cost, ops burden, scaling and latency.
- [ ] Choose one path through an ADR.
- [ ] Least-privilege identity; secrets outside source control.
- [ ] Controlled artefact store; immutable versioned release.
- [ ] Capture config, health, logs, measured latency, resource use and cost.
- [ ] Demonstrate rollback to a previously approved version.
- [ ] Tear down or suspend chargeable resources when unused.

**Exit gate:** documented deployment can be repeated and rolled back; evidence identifies environment and costs. An AWS demonstration is not a live production service.

## Phase 6 — Monitoring and model operations

- [ ] Monitor volume, failures, latency and resources.
- [ ] Monitor schema violations, missingness and feature/prediction distributions vs a baseline.
- [ ] Distinguish data drift, covariate shift, concept drift and measured performance drop.
- [ ] Where labels arrive late, evaluate on a defined cadence; record delay and coverage.
- [ ] Alert thresholds, investigation steps, owner action, escalation; drift score ≠ model failure.
- [ ] Retraining proposal: data-quality checks, fresh evaluation, human approval, rollback.
- [ ] Demonstrate one controlled update and one rollback in the test environment.

**Exit gate:** monitoring leads to a documented decision process. Retraining and deployment are not automatic without review.

## Phase 7 — Portfolio release and technical review

- [ ] Concise architecture walkthrough and end-to-end demonstration.
- [ ] At least one meaningful failure, cause, impact and resolution or remaining risk.
- [ ] Review against acceptance criteria and relevant Production Maturity controls.
- [ ] Record what remains unimplemented; avoid unsupported production-ready claims.

**Exit gate:** a capable engineer can clone, configure, train, evaluate, serve, inspect and operate the demonstration from the documentation alone.
