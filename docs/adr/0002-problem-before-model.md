# ADR 0002 — Problem before model

## Decision

Choose the target, unit of analysis, prediction horizon, prediction time and intended use before selecting an algorithm or downloading a large dataset.

## Alternatives

- Pick a fashionable model first and search for a dataset that fits.
- Start with exploratory notebooks without a frozen problem brief.

## Why

Validation design, leakage controls, metrics and serving mode all depend on the decision context. Model choice without that context invents the wrong success criteria.

## Consequences

[PROBLEM.md](../PROBLEM.md) stays empty until Phase 0. Demand estimation is only a candidate class. Deep learning and complex stacks wait for held-out justification.

## Revisit when

Phase 0 exit gate is met: another engineer can explain what is predicted, when, for whom, on which permitted data, and how success is measured.

## Status

Accepted.
