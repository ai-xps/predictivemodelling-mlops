# 04 — Training-serving skew

## Plain picture

The model saw features built one way in training. If serving builds them differently, predictions are not the experiment you evaluated.

## When this holds

Any transform fitted on data (scalers, encoders, imputers) or any feature that exists only in the training warehouse.

## Numeric sketch (illustration, not a result from this project)

Train scales feature A with mean 10 from rows 1–70. Serving silently uses mean 18 from live traffic. Same raw input becomes a different model input — skew.

## Usual trap

Notebook feature engineering copied by hand into an API.

## Sibling practice

Platform retrieval contracts and projection schemas: versioned interfaces between systems that do not import each other.

## Phase that must demonstrate it

Phases 1 and 4. **specified, not built.**
