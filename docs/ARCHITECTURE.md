# Architecture

This file owns the ten layers, their interfaces, and the target flow. **Target design, 14 December 2026, no running system.** No service is selected. Training and serving stay separate. The same versioned transform is the contract between them. Suggested package directories below are a sketch only; they are not created.

## Context

One bounded supervised-learning demonstration. Public or synthetic data. Local-first. Not a generic MLOps platform. Boundaries: [OBJECTIVES.md](OBJECTIVES.md), [SAFETY.md](../SAFETY.md).

## Layers

| Layer | Responsibility | Expected evidence |
| --- | --- | --- |
| Problem and data contract | Target, unit, prediction time, feature schema, intended use | Problem brief and versioned data contract |
| Data ingestion and validation | Pinned snapshot; schema, types, ranges, missingness, duplicates, quality | Repeatable ingestion and validation report |
| Feature pipeline | Consistent transforms; prevent training-serving skew and leakage | Reusable, tested transformation pipeline |
| Training and experiments | Baselines and candidates with tracked config | Training entry point and experiment history |
| Evaluation and approval | Correct holdout; calibration, slices, uncertainty, errors | Machine-readable report and selection record |
| Model registry and artefacts | Versioned model, metadata, lineage, lifecycle state | Registry entry and model card |
| Inference | Validate inputs; load specified version; typed predictions | API or batch interface with contract tests |
| Release and infrastructure | Repeatable artefact, CI, one chosen environment | Container, CI run, deployment record, rollback |
| Observability | Health, latency, errors, input quality, model signals | Logs, metrics, alerts, operational review |
| Model lifecycle | Review drift and delayed outcomes; approve retrain, promote or rollback | Monitoring note, retraining decision, release history |

## Target control flow

```mermaid
flowchart LR
  sourceData[SourceData] --> validation[DataValidation]
  validation --> features[FeatureTransform]
  features --> training[TrainingAndTracking]
  training --> evaluationGate[EvaluationGate]
  evaluationGate --> registry[ModelRegistry]
  registry --> inference[PackagedInference]
  inference --> deployment[ControlledDeployment]
  deployment --> monitoring[MonitoringAndReview]
  monitoring --> retrain[ApprovedRetrainCandidate]
  retrain --> evaluationGate
```

Caption: target design, 14 December 2026, no running system.

## Interfaces (intended)

- **Data contract → ingestion:** pinned schema; fail on unexpected columns or types.
- **Feature pipeline ↔ training / inference:** identical versioned transform; tests detect divergence.
- **Training → evaluation:** run id, metrics, artefact ids; selection record.
- **Registry → inference:** model version id and lifecycle state; load fails if missing or retired without override.
- **Inference → observability:** structured request/response metadata without secrets or unnecessary personal data.
- **Monitoring → lifecycle:** investigation note; human approval required before retrain or promote.

## Deployment topology

not chosen. Compare AWS options in Phase 5; record the choice in a new ADR. Keep a local-first path without persistent cloud spend. See [adr/0003-stack-not-chosen.md](adr/0003-stack-not-chosen.md).

## Suggested later layout (sketch only — not created)

```txt
production-ml-engineering/
├── README.md
├── pyproject.toml
├── configs/
├── data/                  # small sample or synthetic only
├── docs/
├── src/production_ml/{data,features,training,evaluation,registry,serving,monitoring}/
├── tests/
├── scripts/
└── .github/workflows/
```

Do not add modules until they have a real responsibility.
