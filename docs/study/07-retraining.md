# 07 — Human-reviewed retraining

## Plain picture

Retraining is a release, not a reflex. Proposal → data checks → fresh evaluation → person signs → promote version → keep rollback.

## When this holds

Monitoring fired, or a scheduled review found decay, or new labelled data arrived.

## Numeric sketch (illustration, not a result from this project)

Alert: feature A drift. Investigation finds a schema rename, not concept drift. Action: fix the contract; do not retrain. Alternate path: labelled window shows decay; candidate beats current on the same protocol; human approves `model-004`; rollback to `model-003` verified first.

## Usual trap

Cron job that retrains weekly and auto-promotes.

## Sibling practice

Platform governed claim: human yes/no before acceptance; refusal stored. Same spirit, different artefact.

## Phase that must demonstrate it

Phase 6. **specified, not built.** See [../adr/0005-drift-is-not-a-retrain.md](../adr/0005-drift-is-not-a-retrain.md).
