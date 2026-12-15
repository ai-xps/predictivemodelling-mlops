# Model card

This file owns the model card. **No model exists.** Restrictions below apply when one does.

## Status

| Field | Value |
| --- | --- |
| Model version | none |
| Lifecycle state | none (candidate / validated / approved / deployed / retired — not applicable) |
| Owner / review | not assigned |
| Training data | none — see [DATA_CARD.md](DATA_CARD.md) |
| Evaluation design | specified only — see [EVALUATION.md](EVALUATION.md) |

## Intended use (when a model exists)

Portfolio demonstration of one supervised lifecycle on public or synthetic data. Intended user and decision context: fill from [PROBLEM.md](PROBLEM.md).

## Restrictions

- Not for patient care, clinical validation or real-world operational decisions.
- Not a production service claim without deployment evidence and assurance approval.
- Must not be used outside the documented prediction-time feature set.
- Subgroup findings must state sample size and what the slice cannot support.

## Limitations

No training, no metrics, no calibration, no subgroup table. See [STATUS.md](STATUS.md).

## Ethical / fairness considerations

Document when data and slices exist. Do not invent fairness metrics without denominators.
