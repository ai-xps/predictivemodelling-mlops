# Glossary

This file owns term definitions. Voice: definition, what is counted, an illustration, and what it does not prove. Illustrations are arithmetic examples, not measured results from this project. See [study/SKETCHES.md](study/SKETCHES.md) for the shared population of 100 fictional rows.

## Leakage

**Definition.** Information available at training or evaluation that would not be available at the stated prediction time, or that leaks across splits.

**What is counted.** Features or labels that cross the prediction-time boundary, or rows that share identity across train and test when they should not.

**Illustration.** Using tomorrow's demand to predict tomorrow's demand. Or putting two rows from the same site into both train and test when the unit of deployment is the site.

**What it does not prove.** Finding one leak does not prove the rest of the pipeline is clean.

## Temporal split

**Definition.** Train on earlier time, validate and test on later time.

**What is counted.** Cut points on a time index; no future rows in earlier folds.

**Illustration.** Train rows 1–70, validate 71–85, test 86–100 by time order in the sketch population.

**What it does not prove.** A temporal split does not by itself make the model useful.

## Grouped split

**Definition.** Keep all rows of a group (site, entity, patient-like unit) inside one split.

**What is counted.** Group ids assigned wholly to train, validation or test.

**Illustration.** All four rows of group G7 stay in test; none appear in train.

**What it does not prove.** Grouped splitting does not fix target leakage from future features.

## Discrimination

**Definition.** How well scores rank positives above negatives.

**What is counted.** Ranking metrics with a defined positive class and unit (for example AUC on 10 positives in 100 rows).

**Illustration.** A score that puts all 10 positives in the top 15 ranks discriminates well even if probabilities are wrong.

**What it does not prove.** Strong ranking does not mean predicted probabilities match frequencies. See calibration.

## Calibration

**Definition.** Whether predicted probabilities match observed frequencies in bins or overall.

**What is counted.** Reliability table or proper scoring rule (for example Brier) with defined bins and denominators.

**Illustration.** Ten predictions near 0.8 with only three events means the model is over-confident in that bin.

**What it does not prove.** Perfect calibration does not mean useful ranking or decision utility.

## Decision utility

**Definition.** Value of acting at a chosen threshold given costs of error types.

**What is counted.** Threshold, false-positive and false-negative costs (or task loss), and resulting actions.

**Illustration.** If a false positive costs 1 and a false negative costs 9, the useful threshold is rarely 0.5.

**What it does not prove.** A utility number on a sketch is not a business case for a real service.

## Data drift

**Definition.** Change in the distribution of inputs relative to a reference window.

**What is counted.** Feature distributions or schema/missingness against a baseline.

**Illustration.** Feature A mean moves from 10 to 18 on new traffic.

**What it does not prove.** Drift alone does not prove the model should be retrained.

## Covariate shift

**Definition.** Input distribution P(X) changes while P(Y|X) may stay the same.

**What is counted.** Change in features without claiming the label relationship changed.

**Illustration.** More high-volume sites appear in traffic; the demand relationship per site may be unchanged.

**What it does not prove.** Diagnosing covariate shift does not measure accuracy.

## Concept drift

**Definition.** The relationship P(Y|X) changes.

**What is counted.** Needs outcomes (or a justified proxy) to evidence a changed mapping.

**Illustration.** After a policy change, the same features predict a different demand level.

**What it does not prove.** A drift dashboard without labels does not establish concept drift.

## Performance decay

**Definition.** Measured drop in predictive quality on a defined evaluation.

**What is counted.** Metric and denominator on a labelled window, with method recorded.

**Illustration.** Average precision falls from a recorded baseline on a later labelled month.

**What it does not prove.** Decay on a tiny labelled sample may be noise.

## Training-serving skew

**Definition.** Training and inference apply different feature logic or data.

**What is counted.** Divergent transforms, fill values or feature sets between train and serve.

**Illustration.** Training scales with the train mean; serving silently uses a different mean.

**What it does not prove.** Matching transforms do not prove the model is calibrated.

## Experiment tracker

**Definition.** System that records runs: parameters, metrics, code/data ids, environment.

**What is counted.** Run records linked to reproducible configuration.

**Illustration.** One MLflow-style run id pointing at commit, data hash and metrics.

**What it does not prove.** Tracking a run does not approve the model for deployment.

## Artefact store

**Definition.** Storage for versioned model binaries and associated files.

**What is counted.** Immutable artefact ids and checksums.

**Illustration.** `model-003.pkl` with a recorded hash.

**What it does not prove.** Storing an artefact does not mean it passed evaluation.

## Model registry

**Definition.** Catalogue of model versions with lifecycle state and lineage.

**What is counted.** Version, state (candidate, validated, approved, deployed, retired), links to data/code.

**Illustration.** Version 3 marked approved; version 2 retired after rollback.

**What it does not prove.** A registry entry is not a production SLA.
