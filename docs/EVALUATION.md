# Evaluation

This file owns metric names, denominators, split rules, calibration separate from discrimination, threshold policy, the untouched final test and subgroup limits. **It contains no scores.** Measured results appear only after Phase 2 with dataset version, commit, environment and method.

## Principles

- Baselines before complexity. See [study/01-baseline.md](study/01-baseline.md).
- Validation must reflect deployment. Random splits are wrong when time or groups would leak. See [study/02-validation.md](study/02-validation.md) and [GLOSSARY.md](GLOSSARY.md).
- Discrimination and calibration are evaluated separately. See [study/03-discrimination-calibration-utility.md](study/03-discrimination-calibration-utility.md).
- Thresholds come from an explicit cost/error trade-off, not a default of 0.5.
- Preserve an untouched final test for one controlled assessment after selection.
- Subgroup analysis only where supportable; thin slices must say what they cannot claim. See [study/09-imbalance-subgroups.md](study/09-imbalance-subgroups.md).
- Report uncertainty (for example intervals with defined denominators).

## Split rules (to be fixed in Phase 0–1)

| Strategy | When |
| --- | --- |
| Temporal | Observations ordered in time; prediction uses past to forecast future. |
| Grouped | Repeated rows per unit (for example site or entity); split by group. |
| Random | Only when i.i.d. is defensible for the deployment process. |

Leakage controls and prediction-time feature availability are part of the data contract ([PROBLEM.md](PROBLEM.md), [DATA_CARD.md](DATA_CARD.md)).

## Metric placeholders (names only — no values)

Define each metric and denominator when the task is chosen. Candidates depend on the problem class:

- Ranking / discrimination (for example AUC-ROC, average precision) — define positive class and unit.
- Calibration (for example reliability diagram, Brier) — when probabilities are produced.
- Decision utility — threshold, costs of false positive and false negative, or task-specific loss.
- Regression analogues — when the target is continuous (for example RMSE, MAE) with residual analysis.

Do not invent targets before Phase 0.

## Threshold policy

Select thresholds from an explicit trade-off recorded in the evaluation report. Do not default to 0.5 without justification.

## Final test

The final test set is used once after model selection. Any peek during selection invalidates the claim of an unbiased final estimate.

## Latest verified results

None. [experiments/log.md](experiments/log.md) shows no runs.

## Known gaps

No dataset, no splits, no baselines, no candidate, no calibration plot, no subgroup table. Correct for Backlog.
