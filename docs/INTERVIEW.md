# Interview notes

This file owns the ten spoken explanations. Each names the glossary term, the phase that will demonstrate it, the study note, and the evidence mark **specified, not built**. No benchmark story is invented.

## 1. Why a simple baseline, and when to reject complexity

Start with a naïve and a regularised baseline so a complex model must earn its place on the same holdout. Reject complexity when held-out gain is absent, uncertain or operationally unjustified.  
Terms: see baseline discussion in [study/01-baseline.md](study/01-baseline.md). Phase 2.  
**specified, not built.**

## 2. Temporal, grouped and random validation; leakage

Random splits assume i.i.d. rows. Time-ordered or repeated-group data can leak across folds. Choose the split that mirrors deployment; control prediction-time features.  
Terms: [GLOSSARY.md](GLOSSARY.md) leakage, temporal split, grouped split. [study/02-validation.md](study/02-validation.md). Phases 0–1.  
**specified, not built.**

## 3. Discrimination, calibration and decision utility

Discrimination ranks. Calibration checks probability versus frequency. Decision utility chooses a threshold from costs. Evaluate them separately.  
Terms: [GLOSSARY.md](GLOSSARY.md). [study/03-discrimination-calibration-utility.md](study/03-discrimination-calibration-utility.md). Phase 2.  
**specified, not built.**

## 4. Training-serving skew

Skew appears when train and serve disagree on transforms or available features. Share one versioned pipeline and contract-test it.  
Terms: training-serving skew. [study/04-training-serving-skew.md](study/04-training-serving-skew.md). Phases 1 and 4.  
**specified, not built.**

## 5. Tracker, artefact store and registry

Tracker records runs; artefact store holds binaries; registry holds version, lineage and lifecycle state.  
Terms: [GLOSSARY.md](GLOSSARY.md). [study/05-tracker-registry.md](study/05-tracker-registry.md). Phase 3.  
**specified, not built.**

## 6. Data drift, covariate shift, concept drift, performance decay

Different signals need different evidence. Labels are required to claim concept drift or decay.  
Terms: [GLOSSARY.md](GLOSSARY.md). [study/06-drift.md](study/06-drift.md). Phase 6.  
**specified, not built.**

## 7. Why drift does not auto-imply retrain

Drift triggers investigation. Retrain only after data checks, fresh evaluation, human approval and a rollback path.  
[study/07-retraining.md](study/07-retraining.md). [adr/0005-drift-is-not-a-retrain.md](adr/0005-drift-is-not-a-retrain.md). Phase 6.  
**specified, not built.**

## 8. Promote, compare and roll back

Candidate versus current on the same evaluation; promote an immutable version; prove rollback before trusting cutover.  
Phases 3–6. [OPERATIONS.md](OPERATIONS.md).  
**specified, not built.**

## 9. Online, batch and managed endpoints

Choose one primary mode from latency, cost and workload. Do not build all three by default.  
[study/08-serving-modes.md](study/08-serving-modes.md). [adr/0003-stack-not-chosen.md](adr/0003-stack-not-chosen.md). Phases 0 and 5.  
**specified, not built.**

## 10. Security, privacy, fairness, latency, reliability, cost

They constrain design before model choice: permitted data, least privilege, honest slices, measured latency/cost, safe failure.  
[SECURITY.md](SECURITY.md), [OBJECTIVES.md](OBJECTIVES.md). Phase 0 onward.  
**specified, not built.**
