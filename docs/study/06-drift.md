# 06 — Drift types

## Plain picture

Data drift and covariate shift concern inputs. Concept drift concerns P(Y|X). Performance decay is a measured drop on labelled evaluation. They are not interchangeable.

## When this holds

Live or batch traffic continues after training. Labels may arrive late or not at all.

## Numeric sketch (illustration, not a result from this project)

Feature A mean 10 → 18 ([SKETCHES.md](SKETCHES.md)). Investigate. Without labels you cannot claim concept drift. With labels, a drop in average precision on a defined window is performance decay — still not automatic retrain.

## Usual trap

Treating a drift dashboard green/red light as model failure or as permission to retrain.

## Sibling practice

Operational evaluation (Notion/platform) measures service behaviour; this project’s model metrics are separate when built.

## Phase that must demonstrate it

Phase 6. **specified, not built.**
