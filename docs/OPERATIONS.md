# Operations runbook

This file owns the future runbook: health, logs, rollback, cost control and the retraining proposal. Nothing is deployed. Commands below are **not runnable**. Drift starts an investigation. A person approves retraining after data checks, a fresh evaluation and a rollback path. See [adr/0005-drift-is-not-a-retrain.md](adr/0005-drift-is-not-a-retrain.md).

## Health and readiness

**not runnable.** When an inference service exists: expose health and readiness; fail readiness if the selected model artefact cannot be loaded ([GUIDE.md](GUIDE.md)).

## Logs and metrics

Capture enough to diagnose service and model behaviour. Do not log secrets or unnecessary personal data ([SECURITY.md](SECURITY.md)). Monitor volume, failures, latency, resources, schema violations, missingness and feature/prediction distributions against a documented baseline.

## Monitoring signals

| Signal | Meaning | Action |
| --- | --- | --- |
| Data / covariate drift | Input distribution changed | Investigate; do not auto-retrain |
| Concept drift / performance decay | Relationship or measured quality changed | Investigate with labels if available |
| Schema violation | Contract broken | Reject traffic; fix producer or contract |

A drift score is not proof of model failure. See [study/06-drift.md](study/06-drift.md).

## Retraining proposal

1. Data-quality checks on the new window.
2. Fresh evaluation on the correct holdout design.
3. Human approval with recorded rationale.
4. Promotion of a versioned artefact.
5. Rollback path verified before cutover.

See [study/07-retraining.md](study/07-retraining.md).

## Rollback

Demonstrate rollback to a previously approved version in the test environment before treating promotion as safe. Procedure: **not written** — no deployment.

## Cost control

Estimate before deploying. Small workloads. Budgets/alerts where supported. Destroy or suspend resources when unused. No paid GPU or persistent AWS spend without an explicit budget decision.

## Troubleshooting (today)

| Symptom | Cause | Action |
| --- | --- | --- |
| Nothing installs | No package by design | Read [SETUP.md](SETUP.md) |
| No metrics | No runs | See [experiments/log.md](experiments/log.md) |
| Gate still open | Sequence unfinished | See [STATUS.md](STATUS.md) |
