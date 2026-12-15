# ADR 0005 — Drift is not a retrain

## Decision

Treat drift and related monitoring signals as investigation triggers. Require data-quality checks, a fresh evaluation, human approval and a verified rollback path before retraining or promotion. Do not auto-retrain because a drift statistic moved.

## Alternatives

- Automatic retraining on any significant drift score.
- Ignore monitoring until labels arrive.

## Why

Drift can be schema break, covariate shift, seasonality or noise. Concept drift and performance decay need outcomes. Unattended retraining can promote a worse model and erase a working rollback.

## Consequences

[OPERATIONS.md](../OPERATIONS.md) defines the proposal steps. Phase 6 must demonstrate one controlled update and one rollback. Dashboards alone are not a monitoring strategy.

## Revisit when

Label delay, volume and cost evidence show a semi-automated path with the same human approval gate — still not unbounded self-modification.

## Status

Accepted.
