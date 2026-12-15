# ADR 0004 — Not the platform, not the fine-tuning lab, not the claim-support lab

## Decision

Keep this project distinct from the Healthcare Intelligence Platform, the Fine-Tuning Lab and the claim-support (human-agreement) laboratory. No package imports among them.

## Alternatives

- Embed classical MLOps inside the platform repository.
- Fold lifecycle work into the Fine-Tuning Lab.
- Treat claim-support metrics as model-quality metrics for this project.

## Why

The platform is a RAG/graph application with its own sequence. Fine-tuning studies behaviour adaptation under hardware constraints. Claim-support studies whether judges agree with humans; Notion assigns operational evaluation of the platform service to a different project. Mixing them creates conflicting goals and false completion claims.

## Consequences

Reuse patterns and documentation habits; do not duplicate services. [LINKS.md](../LINKS.md) states boundaries. Fine-tuning remains out of scope for this training pipeline.

## Revisit when

A later, separately evaluated artefact from the Fine-Tuning Lab needs a governed serve path — still as an explicit interface, not a merge of repositories.

## Status

Accepted.
