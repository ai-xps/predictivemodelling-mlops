# 05 — Tracker, artefacts, registry

## Plain picture

An experiment tracker records what you ran. An artefact store keeps the bytes. A model registry says which version is candidate, approved or retired and why.

## When this holds

More than one run exists, or anyone else must reproduce a result.

## Numeric sketch (illustration, not a result from this project)

Run `r-001`: commit `abc`, data hash `d1`, seed 7, val AP = (illustration) 0.40. Artefact `model-001`. Registry state: candidate — not approved. No such run exists yet ([../experiments/log.md](../experiments/log.md)).

## Usual trap

A lone pickle file named `final_model.pkl` with no data or code pin.

## Sibling practice

finetune_model_lab experiment log and MLflow ADR pattern; AI_DS_Learning lab result JSON under provenance.

## Phase that must demonstrate it

Phase 3. **specified, not built.**
