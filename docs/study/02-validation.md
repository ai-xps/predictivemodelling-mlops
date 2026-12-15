# 02 — Validation and leakage

## Plain picture

Train / validation / test answer different questions. Extends [AI_DS_Learning/vault/concepts/eval/train-val-test.md](../../../AI_DS_Learning/vault/concepts/eval/train-val-test.md). That card’s i.i.d. assumption is exactly what fails when time or groups structure the data.

## When this holds

Deployment uses past → future, or predictions are about groups that repeat. Then random row splits can leak.

## Numeric sketch (illustration, not a result from this project)

S100 temporal cut: train 1–70, val 71–85, test 86–100. A random split that puts row 95 in train and row 10 in test trains on the future. Grouped: keep all four rows of G7 in one split.

## Usual trap

Tuning on the test set, or random-splitting panel data by row.

## Sibling practice

Train/val/test card in AI_DS_Learning; held-out honesty in finetune_model_lab protocol.

## Phase that must demonstrate it

Phases 0–1. **specified, not built.**
