# MultiNash v2 — Independent validation summary

**Validation run:** `run_20261210T200217Z`  
**Optimiser run:** `run_20261210T142707808226Z`  
**Frozen Monte Carlo input:** `run_20261208T230204982021Z`

## Audit outcome

| Indicator | Result |
|---|---:|
| Independent checks passed | 79 |
| Failed checks | 0 |
| Warnings | 0 |
| Optimised scenarios | 1,000 |
| TRAIN / TEST | 500 / 500 |
| Feasible global incumbents | 948 / 1,000 (94.8%) |
| Exhaustive discrete searches completed | 53 / 1,000 (5.3%) |
| Completed cases checked against unbudgeted references | 53 |
| Deep reconstruction scenarios | 20 |
| Deep reconstruction issue grids | 192 |
| TRAIN-only reliability threshold tau3 | 0.8007044060 |

## Empirically conditioned scenario generation

- Source contracts: 31,057 across 2025 Q3, 2026 Q1, and 2026 Q2 MCC snapshots.
- Independent source groups: 15,085; TRAIN 8,463, validation 1,493, TEST 5,129.
- Monte Carlo scenarios: 93,171 (three per source contract).
- Issue-node records: 917,948.
- Coupling-edge records: 4,516,249.
- Pydantic V2 round-trip validation: 93,171 / 93,171 passed.

The corpus provides contractual documents and metadata, not private bargaining information or verified post-signing breach histories. Negotiation preferences, BATNA-related quantities, ZOPA boundaries, and stress event times/indicators are generated or modelled. The resulting data are synthetic but empirically conditioned, not observed negotiations.

## Held-out Weibull AFT ablation

All three models were evaluated on the same 98,400 TEST issue rows with 1,034 synthetic events (prevalence 0.010508).

| Model | Brier | Log loss | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|
| M0 structural baseline | 0.010330 | 0.056067 | 0.668480 | 0.026676 |
| M1 + NDCAD | **0.010324** | **0.055818** | **0.679356** | **0.027546** |
| M2 + NDCAD + asymmetry | 0.010324 | 0.055830 | 0.679226 | 0.027456 |

M1 had the best point estimate on all four metrics. M2 did not demonstrate further predictive improvement over M1. These are synthetic-DGP results and do not establish real-world contractual-breach prediction.

## Cluster-bootstrap contrasts

Paired scenario-cluster bootstrap used 2,000 replicates.

| Contrast | Metric | Mean difference | 95% interval |
|---|---|---:|---:|
| M1 - M0 | Brier | -5.84e-6 | [-1.179e-5, -1.39e-7] |
| M1 - M0 | Log loss | -2.50e-4 | [-3.93e-4, -1.13e-4] |
| M1 - M0 | ROC-AUC | 0.010936 | [0.004608, 0.017229] |
| M1 - M0 | PR-AUC | 0.000905 | [-0.000220, 0.002112] |
| M2 - M1 | Brier | 6.92e-7 | [5.70e-8, 1.3567e-6] |
| M2 - M1 | Log loss | 1.17e-5 | [-3.41e-6, 2.75e-5] |
| M2 - M1 | ROC-AUC | -0.000129 | [-0.000807, 0.000578] |
| M2 - M1 | PR-AUC | -0.0000844 | [-0.000339, 0.000145] |

## Optimiser and algorithm checks

- Global merge-evaluation cap: 250,000 per scenario.
- Full Local Nash candidate grid: 101 points per issue.
- Local frontier groups audited: 9,774; no dominated persisted 2D, 3D, or safe-4D frontier points were found under the configured tolerance.
- Safe-4D states exported: 791,374.
- Deep 101-point reconstruction: 20 scenarios / 192 issue grids; maximum decision error 7.11e-15; all saved 2D, 3D, and 4D frontier index sets matched.
- Kung 2D/3D/4D tests against pairwise brute-force references: 66 passed.
- Incremental four-coordinate composition tests: 100 passed.
- Small exact 4D-to-3D aggregation comparisons: 14 passed.
- Completed global solutions independently checked against unbudgeted references: 53 passed.
- Common-shock mixture identity and 14 hypervolume inclusion-exclusion checks passed.

## Interpretation limits

1. The 94.8% rate is the share of scenarios with feasible full-vector incumbents; it is not a global-optimality rate.
2. Only 5.3% of the discrete hierarchical searches completed exhaustively. Budget-limited frontiers are not complete global Pareto frontiers.
3. Exactness claims are restricted to the declared 101-point discrete grid and the stated componentwise dominance assumptions.
4. The common-shock model is a two-state Bernoulli mixture with conditional independence across issue components, not a general copula.
5. Event times and indicators are controlled synthetic stress outcomes, not observed contractual breaches.
6. Dimensional extrapolation is exploratory and is not a validated performance forecast.

The full check-by-check record, 11 LaTeX table exports, and 19 diagnostic figure outputs remain in the frozen validation directory identified by the run ID. They are not all mirrored into this repository.
