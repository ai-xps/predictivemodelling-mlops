# Data card

This file owns provenance and the dataset acceptance gate. **No dataset is selected.** Licence, URL, checksum and retrieval date are blank.

## Acceptance gate (must all pass before use)

1. The target is observable.
2. The prediction time is explicit.
3. Features would genuinely be available at prediction time.
4. The split strategy mirrors intended use.
5. The dataset can be used and redistributed under its licence.

## Provenance (empty)

| Field | Value |
| --- | --- |
| Source URL | |
| Licence | |
| Retrieval date | |
| Version / checksum | |
| Feature definitions | not written |
| Known collection limitations | not written |
| Transformations | none |

## Policy

- Public or synthetic only. No NHS patient data. No Kainos source material. See [SAFETY.md](../SAFETY.md).
- Candidate class: non-personal tabular forecasting or regression (for example demand estimation) — not selected. See [PROBLEM.md](PROBLEM.md).
- Small synthetic data is an acceptable fallback.
- Keep restricted or large data out of Git; use fixtures or generated synthetic data for tests.

## Quality notes

not written — no snapshot loaded.
