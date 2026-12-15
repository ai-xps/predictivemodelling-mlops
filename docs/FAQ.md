# FAQ

This file owns engineer questions. Answers explain why and link to the owner file. Terms are defined in [GLOSSARY.md](GLOSSARY.md). Interview delivery is in [INTERVIEW.md](INTERVIEW.md).

## What problem does this solve?

It specifies how to frame, train, evaluate, serve, monitor and roll back one supervised model so a portfolio shows system judgement, not only a notebook score. See [OBJECTIVES.md](OBJECTIVES.md).

## Who is it for?

Engineers preparing AI/ML roles who already have (or are finishing) the Healthcare Intelligence Platform sequence. Study notes can be read now; the build waits. See [STATUS.md](STATUS.md).

## What is in / out of scope?

In: one public/synthetic supervised use case through a full lifecycle. Out: second platform, clinical use, fine-tuning LLMs, automatic retraining, multi-cloud for its own sake. Full lists: [OBJECTIVES.md](OBJECTIVES.md).

## How does the architecture work?

Ten layers from data contract to model lifecycle; training and serving share one versioned transform. Diagram and interfaces: [ARCHITECTURE.md](ARCHITECTURE.md). Target design only — no running system.

## How do I install / run it?

You do not. There is no package. [SETUP.md](SETUP.md). Study without a model: [LEARNING_PATH.md](LEARNING_PATH.md).

## What configuration and credentials are needed?

None today. Future secrets stay outside git. [SECURITY.md](SECURITY.md).

## What data is accepted and permitted?

Public or synthetic with a verified licence after the acceptance gate. No NHS patient data, no Kainos material. [DATA_CARD.md](DATA_CARD.md), [SAFETY.md](../SAFETY.md).

## How do I test / evaluate it?

Nothing measurable exists yet. When built: baselines, correct splits, discrimination and calibration separate, untouched final test. [EVALUATION.md](EVALUATION.md).

## How do I interpret results?

There are no results. [experiments/log.md](experiments/log.md) shows no runs. When results exist, each metric needs a denominator and uncertainty statement.

## What happens on missing / contradictory input or failure?

Required behaviour (reject invalid input, fail if the model cannot load) is specified in [GUIDE.md](GUIDE.md). Not observed — no API.

## What are the security / privacy boundaries?

Public/synthetic data, no secrets in repo, human approval for promotion and retrain. [SECURITY.md](SECURITY.md).

## What is not supported or validated?

Any model, deploy, latency, cost or clinical claim. Built-system score is 0/10. [STATUS.md](STATUS.md).

## How do I troubleshoot common failures?

Empty repo symptoms and gate status: [OPERATIONS.md](OPERATIONS.md).

## How can I extend it safely?

Only after Phase 0 decisions; new modules need a real responsibility and an ADR when the stack changes. [ARCHITECTURE.md](ARCHITECTURE.md), [adr/0003-stack-not-chosen.md](adr/0003-stack-not-chosen.md).

## What are the known limitations and next milestones?

Deferred until the sequencing gate closes. Next action when activated: Phase 0 only. [STATUS.md](STATUS.md), [PHASES.md](PHASES.md).

## Why is this deferred?

The portfolio sequence prioritises the governed workflow, operational evaluation and domain transfer. Notion marks this project Backlog / Later and blocked by those three. Starting early would compete with the flagship platform. [STATUS.md](STATUS.md), [adr/0001-deferred-until-sequence.md](adr/0001-deferred-until-sequence.md).

## Why might a random train/test split be wrong?

Temporal or grouped structure can leak information across splits so the holdout no longer mirrors deployment. Choose validation that reflects how predictions will be made. [EVALUATION.md](EVALUATION.md), [study/02-validation.md](study/02-validation.md).

## Why evaluate discrimination and calibration separately?

A model can rank well while probabilities are wrong, or look calibrated while ranking is weak. Decisions that need probabilities need both stories. [study/03-discrimination-calibration-utility.md](study/03-discrimination-calibration-utility.md).

## Why is a drift dashboard not a monitoring strategy?

Drift is a signal to investigate. Retraining needs suitable data, a defined evaluation, human approval and a rollback path. [OPERATIONS.md](OPERATIONS.md), [adr/0005-drift-is-not-a-retrain.md](adr/0005-drift-is-not-a-retrain.md).

## Is this the same as the Healthcare Intelligence Platform?

No. That repo is the RAG/graph application. This project is a classical ML lifecycle. [adr/0004-not-the-platform-or-the-lab.md](adr/0004-not-the-platform-or-the-lab.md).

## Is this the same as the Fine-Tuning Lab or the claim-support lab?

No. Fine-tuning adapts LLM behaviour. Claim-support studies judge agreement. Neither replaces this lifecycle, and neither is Segment 3 operational evaluation of the platform. [LINKS.md](LINKS.md).

## Does deploying a demonstration mean production-ready?

No. Production readiness needs operating context, evidence, owners and assurance approval. [SAFETY.md](../SAFETY.md).

## Must it use AWS / deep learning / automatic retrain?

AWS: one reference path later, service chosen from workload. Deep learning: only with held-out evidence. Automatic retrain: no. [adr/0003-stack-not-chosen.md](adr/0003-stack-not-chosen.md), [adr/0005-drift-is-not-a-retrain.md](adr/0005-drift-is-not-a-retrain.md).
