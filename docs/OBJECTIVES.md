# Objectives and acceptance criteria

This file owns outcomes, scope, non-goals, assumptions, acceptance criteria and the evidence each claim will need. It does not teach the statistics; see [EVALUATION.md](EVALUATION.md) and [study/](study/). Latency, cost and accuracy targets stay unset until Phase 0.

## User / problem context

An engineer who must show judgement across a full supervised-learning lifecycle, not only a notebook score. Intended use: portfolio demonstration on public or synthetic data. Decision context: not chosen — see [PROBLEM.md](PROBLEM.md).

## Target outcomes

By the end, the repository should show that you can:

1. Translate a real-world question into a measurable prediction task (unit, target, horizon, user, decision context).
2. Build a repeatable data pipeline with provenance, schema and quality checks, versioned transforms and leakage controls.
3. Establish simple statistical and ML baselines before more complex algorithms.
4. Select validation that reflects use, including temporal or grouped validation where random splitting would mislead.
5. Assess predictive performance, calibration, uncertainty, subgroup behaviour and decision thresholds with task-appropriate metrics.
6. Track experiments and preserve lineage of data, code, parameters, environment, artefacts and evaluation.
7. Package a model behind a stable batch or online inference contract with input validation and consistent preprocessing.
8. Automate tests and release checks, deploy one bounded service or batch workflow, and demonstrate controlled promotion and rollback.
9. Monitor data quality, feature and prediction behaviour, service health and model performance when labels arrive.
10. Define a human-reviewed retraining and release process with evidence-based triggers, not automatic retraining from a drift statistic alone.
11. Explain architecture, trade-offs, risks and limitations and demonstrate the path from data to prediction to operational evidence.

## In scope (first release)

- One supervised-learning use case on public or synthetic data.
- Data inspection, validation, provenance, features and reproducible transforms.
- Baselines and a justified model comparison.
- Statistical evaluation, calibration and threshold analysis where relevant.
- Experiment tracking, artefact versioning and a lightweight registry.
- Separate training and inference workflows.
- One serving mode (typed online API or batch). Second mode only if required.
- Tests, containerisation, CI and one cost-conscious AWS path.
- Monitoring, review, rollback and approved retraining.
- Model card, data documentation, ADRs, evaluation report and runbook.

## Explicit non-goals

- A second general-purpose AI platform or a rewrite of the Healthcare Intelligence Platform.
- Clinical deployment, patient-level decision support, patient data or clinical validation claims.
- Employer-confidential data, credentials or proprietary code.
- Multi-cloud, Kubernetes, service meshes, a full feature store or distributed processing unless evidence requires them.
- Unbounded automated retraining, autonomous promotion or online self-modification.
- Fine-tuning LLMs (belongs in the Fine-Tuning Lab).
- Leaderboard optimisation without a defensible deployment and evaluation context.

## Assumptions

- The sequencing gate in [STATUS.md](STATUS.md) stays open until operational evaluation and domain transfer complete, unless priorities are deliberately changed.
- Data will be public or synthetic with a verified licence.
- Local-first development is preferred; persistent cloud spend needs an explicit budget decision.

## Dependencies

Companion control frameworks (not duplicate infrastructure): Production Maturity & Assurance Programme; AI Lifecycle & Human Oversight. Patterns from the Healthcare Intelligence Platform, Operational evaluation discipline, AI Engineering Bridge habits. See [LINKS.md](LINKS.md).

## Acceptance criteria and required evidence

| Criterion | Evidence required |
| --- | --- |
| Documented prediction problem, intended use, prediction-time boundary, permitted dataset | [PROBLEM.md](PROBLEM.md), [DATA_CARD.md](DATA_CARD.md) filled |
| Reproducible data and feature pipeline with provenance and automated quality checks | Commands, validation report, tests |
| Validation that prevents temporal, group or target leakage as appropriate | Split design in evaluation report |
| Simple baseline and ≥1 justified candidate on the same held-out data | Evaluation report |
| Evaluation with task metrics, error analysis, calibration where relevant, uncertainty, supported subgroups | [EVALUATION.md](EVALUATION.md) filled with measured results |
| Untouched final test, denominators documented | Final test section |
| Experiment tracking and artefacts linked to code, data, features, config | [experiments/log.md](experiments/log.md) |
| Model card and explicit approval/promotion state | [MODEL_CARD.md](MODEL_CARD.md) |
| Reproducible inference with typed contracts and failure tests | Serving tests |
| Automated CI and repeatable package/container or batch runtime | CI run, container or batch record |
| One measured, cost-conscious AWS deploy with health, logs, rollback | Deployment record |
| Monitoring for service health and data/model signals with actionable review | Operations note |
| Controlled retraining proposal and update/rollback demonstration | Retraining decision record |
| Complete technical and operational documentation | Doc review on definition of done |

Specific performance, latency, availability and cost targets must be set from the chosen use case in Phase 0. Do not invent them before those requirements exist.

## Definition of done

All acceptance rows have evidence. Documentation is reviewed and not materially stale. No production-ready claim beyond what deployment evidence supports. See [PHASES.md](PHASES.md) Phase 7.
