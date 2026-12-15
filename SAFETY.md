# Safety

This file owns prohibited use for this project.

## What this folder is

A deferred specification and study track for one classical supervised-learning lifecycle. Public or synthetic data only when a dataset is later chosen. See [docs/STATUS.md](docs/STATUS.md).

## What this folder must not be used for

- NHS patient data, identifiable personal data, or Kainos source material.
- Clinical decision support, diagnosis, triage, or any claim of clinical validation.
- A second Healthcare Intelligence Platform, bank system, or production agent.
- A claim that this demonstration is production-ready. Production readiness needs an operating context, evidence, owners and approval under the relevant assurance programme.
- Automatic model promotion or unattended retraining without a human review.

## FHIR and clinical resources

This is not a clinical system. Do not invent FHIR Patient, Observation, Encounter or Claim records for a dataset that has not been chosen. A later public dataset can reopen that choice in a new decision record.

## Healthcare context

Facts that change in documents belong in the Healthcare Intelligence Platform. Behaviour fine-tuning belongs in the Fine-Tuning Lab. Judge agreement belongs in the claim-support laboratory. This project, when activated, studies how one supervised model is framed, selected, served, monitored and rolled back.
