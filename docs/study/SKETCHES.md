# Shared sketches

This file owns the shared arithmetic so study notes do not invent different toy populations. **Every count is an illustration, not a result from this project.**

## Population S100

100 fictional rows.

| Field | Illustration |
| --- | --- |
| Time index | Rows ordered 1…100 (earlier → later) |
| Group id | 25 groups of 4 rows each (G1…G25) |
| Positive class | 10 positives, 90 negatives |
| Thin subgroup | Group G7: 4 rows, 1 positive |
| Score | Ranks all 10 positives in the top 15; probabilities over-confident (see reliability sketch) |

## Suggested temporal cut

- Train: rows 1–70  
- Validation: rows 71–85  
- Test: rows 86–100  

## Reliability sketch (illustration)

| Predicted probability bin | Predictions in bin | Observed events | Noted issue |
| --- | --- | --- | --- |
| ~0.2 | 40 | 8 | under-confident or noisy |
| ~0.5 | 30 | 5 | slightly over-confident |
| ~0.8 | 20 | 3 | over-confident |

Ranks well; calibrated poorly. Discrimination ≠ calibration.

## Accuracy trap (illustration)

Always predict negative → accuracy 90/100 = 0.90, recall of positives = 0. That number is not useful decision performance.

## Drift sketch (illustration)

Reference mean of feature A = 10. New window mean = 18. Signal to investigate — not automatic proof the model failed.
