# Explainer Q&A — Production ML Engineering (deferred)

**One line:** Deferred specification and study track for one classical supervised-learning lifecycle. No model trained here.

**How to read:** Start at Q1. Later answers build on earlier ones. When an answer claims something exists, it names a file.

**Audience:** Engineers studying ML systems judgement before the build is activated.

**Related:** [LEARNING_PATH.md](LEARNING_PATH.md), [LINKS.md](LINKS.md), [STATUS.md](STATUS.md).

---

## What this folder is

### Q1. What is this repo?

A deferred specification and study track for one end-to-end supervised ML lifecycle. See [../README.md](../README.md).

### Q2. Has a model been trained?

No. Creating the specification does not train, deploy or validate a model. [STATUS.md](STATUS.md).

### Q3. Is there something to install?

No. [SETUP.md](SETUP.md) — commands are `not runnable`.

### Q4. Where do I study without building?

[LEARNING_PATH.md](LEARNING_PATH.md) and [study/](study/).

### Q5. What does “training” mean in the study track?

Study and elaboration. It does not mean fitting an estimator.

---

## The open gate

### Q6. Why is this deferred?

Governed workflow, operational evaluation and domain transfer stay ahead unless reprioritised. [adr/0001-deferred-until-sequence.md](adr/0001-deferred-until-sequence.md).

### Q7. What is Notion’s status?

Backlog / Later on [Production ML Engineering](https://app.notion.com/p/4316604d0ea78184af6fe5b73c246ce7). Fetched evidence in [STATUS.md](STATUS.md).

### Q8. Is the claim-support lab Segment 3?

No. Segment 3 is operational evaluation of the platform service. `llmeval_humanagreement` studies judge agreement. [LINKS.md](LINKS.md).

### Q9. Does a human stop in the platform close the gate?

No. Notion still lists blockers. [STATUS.md](STATUS.md) records both facts and keeps the gate open.

### Q10. What is the next action when activated?

Phase 0 only. [PHASES.md](PHASES.md).

---

## Prediction problem

### Q11. What is predicted?

Not chosen. [PROBLEM.md](PROBLEM.md).

### Q12. Why problem before model?

Validation, metrics and serving depend on the decision context. [adr/0002-problem-before-model.md](adr/0002-problem-before-model.md).

### Q13. Is demand estimation the dataset?

No. It is a candidate class of problem, not a selected dataset. [PROBLEM.md](PROBLEM.md).

### Q14. What is the data acceptance gate?

Observable target, explicit prediction time, features available then, split mirrors use, licence allows use. [DATA_CARD.md](DATA_CARD.md).

### Q15. Can NHS patient data be used?

No. [SAFETY.md](../SAFETY.md).

---

## Data and leakage

### Q16. What is leakage?

Information that would not be available at prediction time, or that crosses splits wrongly. [GLOSSARY.md](GLOSSARY.md).

### Q17. Where is a worked picture?

[study/02-validation.md](study/02-validation.md) and [study/10-causal-versus-predictive.md](study/10-causal-versus-predictive.md).

### Q18. What shared numbers do sketches use?

Population S100 in [study/SKETCHES.md](study/SKETCHES.md). Illustrations only.

### Q19. Is FHIR used here?

Not invented. This is not a clinical system. [SAFETY.md](../SAFETY.md).

### Q20. Where is provenance recorded when data exists?

[DATA_CARD.md](DATA_CARD.md) — currently empty.

---

## Validation

### Q21. Why might random splitting be wrong?

Time or groups can leak across folds. [FAQ.md](FAQ.md), [study/02-validation.md](study/02-validation.md).

### Q22. What does the AI_DS train/val/test card assume?

i.i.d. splits — the assumption that fails for temporal/grouped deployment. Link from [study/02-validation.md](study/02-validation.md).

### Q23. When is the final test used?

Once after selection. [EVALUATION.md](EVALUATION.md).

### Q24. Does reading Phase 1 complete Phase 1?

No. Need a runnable or inspectable artefact. [PHASES.md](PHASES.md).

### Q25. Quality rung for learning goals?

not yet — every build step specified, not built. [LEARNING_PATH.md](LEARNING_PATH.md).

---

## Discrimination and calibration

### Q26. Difference between discrimination and calibration?

Ranking versus probability-versus-frequency. [GLOSSARY.md](GLOSSARY.md); [study/03-discrimination-calibration-utility.md](study/03-discrimination-calibration-utility.md).

### Q27. Can both be true at once in a sketch?

S100 ranks well and is over-confident in the high bin. [study/SKETCHES.md](study/SKETCHES.md).

### Q28. What is decision utility?

Value of acting at a threshold given error costs. [GLOSSARY.md](GLOSSARY.md).

### Q29. Default threshold 0.5?

Only if justified by an explicit trade-off. [EVALUATION.md](EVALUATION.md).

### Q30. Are there scores in EVALUATION.md?

No.

---

## Imbalance and thresholds

### Q31. Why is 90% accuracy a trap on S100?

Majority class baseline; positive recall can be zero. [study/09-imbalance-subgroups.md](study/09-imbalance-subgroups.md).

### Q32. What about subgroup G7?

Four rows — refuse strong slice claims. Same note.

### Q33. Where are metric denominators defined?

When the task exists, in [EVALUATION.md](EVALUATION.md).

---

## Baselines and complexity

### Q34. Why baselines first?

Complexity must beat a simple reference on the same holdout. [study/01-baseline.md](study/01-baseline.md).

### Q35. Deep learning?

Only with held-out evidence. [adr/0003-stack-not-chosen.md](adr/0003-stack-not-chosen.md).

### Q36. Is the stack chosen?

No. Starting candidates only. Same ADR.

---

## Tracking and registry

### Q37. Tracker vs artefact store vs registry?

Runs vs bytes vs lifecycle/lineage. [study/05-tracker-registry.md](study/05-tracker-registry.md).

### Q38. Any runs logged?

No. [experiments/log.md](experiments/log.md).

### Q39. Does a model card exist?

An empty card stating no model exists. [MODEL_CARD.md](MODEL_CARD.md).

---

## Serving and drift

### Q40. Online vs batch?

Choose one primary mode from workload. [study/08-serving-modes.md](study/08-serving-modes.md).

### Q41. What is training-serving skew?

Different feature logic between train and serve. [study/04-training-serving-skew.md](study/04-training-serving-skew.md).

### Q42. Data drift vs concept drift?

Inputs vs P(Y|X). [study/06-drift.md](study/06-drift.md).

### Q43. Does drift auto-retrain?

No. [adr/0005-drift-is-not-a-retrain.md](adr/0005-drift-is-not-a-retrain.md).

### Q44. Monitoring strategy minimum?

Signals, thresholds, investigation steps, owner action, escalation — not a dashboard alone. [OPERATIONS.md](OPERATIONS.md).

---

## What must not be claimed

### Q45. Is this the Healthcare Intelligence Platform?

No. [adr/0004-not-the-platform-or-the-lab.md](adr/0004-not-the-platform-or-the-lab.md).

### Q46. Is this production-ready?

No. [SAFETY.md](../SAFETY.md).

### Q47. Built-system score?

0/10. Specification/study can be complete without a pipeline. [STATUS.md](STATUS.md).

### Q48. Where is the architecture diagram?

[ARCHITECTURE.md](ARCHITECTURE.md) — captioned target design, 14 December 2026, no running system.

### Q49. Where is the vault spin-off?

`AI_DS_Learning/vault/concepts/mlops/` — review cards; vault does not import this folder.

### Q50. How do I walk interview answers?

[INTERVIEW.md](INTERVIEW.md) — each marked **specified, not built**.
