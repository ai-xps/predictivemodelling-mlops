# Security, privacy and governance

This file owns the trust boundary, data class, licence state, secret rule, human approval and what a future log must not contain.

## Trust boundary

| Zone | Content |
| --- | --- |
| This repository | Specification, study notes, later public/synthetic fixtures and code |
| Outside | Cloud credentials, private datasets, employer material, NHS patient data |

No service listens here today. When inference exists, untrusted clients must not reach secrets or write to the model registry without controlled identity.

## Data classification

Public or synthetic only when a dataset is chosen. Licence: **unknown** until [DATA_CARD.md](DATA_CARD.md) is filled. No patient data. No clinical use. See [SAFETY.md](../SAFETY.md).

## Secrets

- No secrets in source control.
- `.env` and key material are gitignored.
- Least-privilege cloud identity when AWS is used.
- Controlled artefact access.

## Human approval and auditability

Model promotion, retraining and rollback require a recorded human decision ([OPERATIONS.md](OPERATIONS.md), [adr/0005-drift-is-not-a-retrain.md](adr/0005-drift-is-not-a-retrain.md)). Companion controls: Production Maturity and AI Lifecycle pages in [LINKS.md](LINKS.md) — reuse patterns; do not invent conflicting governance.

## What future logs must not contain

Secrets, credentials, unnecessary personal data, and any content that would make a teaching log look like a patient record.

## Threat notes (high level)

- Supply-chain: pin dependencies when a package exists; scan containers when built.
- Model artefact tampering: versioned store and integrity checks — **specified, not built**.
- Prompt/injection concerns belong to the RAG platform, not this classical ML path.
