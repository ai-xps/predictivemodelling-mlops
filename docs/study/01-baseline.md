# 01 — Baseline before complexity

## Plain picture

Before a complex model, fit something almost trivial (for example predict the training mean, or always the majority class) and a simple regularised model. The complex candidate must beat them on the same validation data.

## When this holds

You have a defined target and a frozen split. Complexity is a hypothesis, not a default.

## Numeric sketch (illustration, not a result from this project)

On S100 ([SKETCHES.md](SKETCHES.md)): majority-class baseline accuracy 0.90 with positive recall 0. A regularised linear model might lift ranking; a large tree ensemble that does not improve validation average precision is rejected.

## Usual trap

Reporting only the complex model’s score with no baseline comparison.

## Sibling practice

[AI_DS_Learning](../../../AI_DS_Learning) bias–variance and train/val/test cards: choose on validation, report test once.

## Phase that must demonstrate it

Phase 2. **specified, not built.**
