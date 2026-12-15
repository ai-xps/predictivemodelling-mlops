# Learning path

Study now, without a model. This file owns the order. Every goal uses four layers (plain, build, trade-off, interview) from the Healthcare Intelligence Platform learning path style. **Quality rung for every goal: not yet.** Every build step is **specified, not built**. Completing study does not complete a [PHASES.md](PHASES.md) phase.

## Layers

1. **Plain** — picture and reason to care  
2. **Build** — future file or test (does not exist yet)  
3. **Trade-off** — what this project refuses  
4. **Interview** — [INTERVIEW.md](INTERVIEW.md)

## Goals

| # | Goal | Plain / study note | Build (missing) | Trade-off | Interview |
| --- | --- | --- | --- | --- | --- |
| 1 | Baseline before complexity | [study/01-baseline.md](study/01-baseline.md) | future `tests/test_baselines.py` — **specified, not built** | Reject deep learning / extra trees without held-out gain | §1 |
| 2 | Validation and leakage | [study/02-validation.md](study/02-validation.md) | future split module + leakage tests — **specified, not built** | Refuse random split when time or grouping would leak | §2 |
| 3 | Discrimination vs calibration vs utility | [study/03-discrimination-calibration-utility.md](study/03-discrimination-calibration-utility.md) | future eval report sections — **specified, not built** | Refuse a single accuracy headline | §3 |
| 4 | Training-serving skew | [study/04-training-serving-skew.md](study/04-training-serving-skew.md) | shared pipeline + contract tests — **specified, not built** | Refuse divergent notebook transforms at serve time | §4 |
| 5 | Tracker and registry | [study/05-tracker-registry.md](study/05-tracker-registry.md) | MLflow-style runs + registry states — **specified, not built** | Refuse “best pickle on disk” without lineage | §5 |
| 6 | Drift types | [study/06-drift.md](study/06-drift.md) | monitoring note + thresholds — **specified, not built** | Refuse dashboard-as-strategy | §6 |
| 7 | Human-reviewed retraining | [study/07-retraining.md](study/07-retraining.md) | proposal record + rollback demo — **specified, not built** | Refuse automatic retrain on drift alone | §7 |
| 8 | Serving modes | [study/08-serving-modes.md](study/08-serving-modes.md) | one chosen API or batch entry — **specified, not built** | Refuse building online + batch + managed by default | §8–9 |
| 9 | Imbalance and subgroups | [study/09-imbalance-subgroups.md](study/09-imbalance-subgroups.md) | slice table with denominators — **specified, not built** | Refuse accuracy on a 10-in-100 class as the story | §3, §10 |
| 10 | Causal vs predictive | [study/10-causal-versus-predictive.md](study/10-causal-versus-predictive.md) | prediction-time feature list in problem brief — **specified, not built** | Refuse intervention claims from predictive fit | §10 |

Shared numbers: [study/SKETCHES.md](study/SKETCHES.md). Fifty questions: [EXPLAINER_QA.md](EXPLAINER_QA.md). Vault spin-off: `AI_DS_Learning/vault/concepts/mlops/`.
