# Setup and environment

This file owns today's environment and the future local-first rule. There is no installable package yet.

## Today (14 December 2026)

| Item | State |
| --- | --- |
| `pyproject.toml` | absent |
| Virtual environment | not created |
| Optional services (MLflow, API, cloud) | not running |
| Secrets / `.env` | none; none should be committed ([SECURITY.md](SECURITY.md)) |
| Teardown | nothing chargeable exists |

## Quick start

**not runnable.** There is nothing to install or run. Read [../README.md](../README.md) and [LEARNING_PATH.md](LEARNING_PATH.md).

## Future supported runtime (rule, not installed)

- OS: macOS or Linux suitable for local Python development.
- Language: Python (version pinned when `pyproject.toml` appears).
- Data work candidates: pandas, NumPy; Polars only if justified.
- Baseline modelling candidate: scikit-learn.
- Tracker candidate: MLflow — not installed.
- Inference: FastAPI or batch — not chosen.

See [adr/0003-stack-not-chosen.md](adr/0003-stack-not-chosen.md).

## Future commands (all `not runnable` until implemented)

```bash
# not runnable — package does not exist
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest -q
```

Label every command `unverified` until executed in a clean environment and recorded with commit, date and result.

## Secrets

Never commit `.env`, cloud keys or credentials. Future secrets stay outside source control. See [SECURITY.md](SECURITY.md).

## Teardown

When a cloud experiment exists: destroy or suspend chargeable resources when unused. No paid GPU or persistent AWS spend without an explicit budget decision ([OBJECTIVES.md](OBJECTIVES.md)).
