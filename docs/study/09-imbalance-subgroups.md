# 09 — Class imbalance and subgroups

## Plain picture

Rare positives make accuracy look high while the model ignores the class you care about. Thin subgroups cannot support strong claims.

## When this holds

Class rates are skewed, or stakeholders ask “does it work for group X?” with few rows.

## Numeric sketch (illustration, not a result from this project)

S100: 10 positives. Majority baseline accuracy 0.90, positive recall 0 ([SKETCHES.md](SKETCHES.md)). Subgroup G7: 4 rows, 1 positive — any “G7 accuracy” is anecdote, not a defensible slice metric. Report n and refuse over-claim.

## Usual trap

Optimising accuracy; publishing a slice table without denominators.

## Sibling practice

llmeval glossary: undefined rate when denominator is 0; Wilson intervals need clear n.

## Phase that must demonstrate it

Phase 2. **specified, not built.**
