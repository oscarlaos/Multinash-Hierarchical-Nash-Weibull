# MultiNash v2 — JAIR manuscript source

## Project description

MultiNash V2 is a hierarchical computational architecture for multi-issue contractual bargaining that integrates bilateral Nash bargaining, issue-level Pareto-frontier extraction, global Meta-Nash aggregation, and Weibull accelerated-failure-time (AFT) reliability modelling.

For each contractual issue, the framework characterises bilateral utility trade-offs through Local Nash 2D, derives negotiation-related descriptors including NDCAD and sacrifice asymmetry, and evaluates the complete 101-point admissible decision grid in Local Nash 3D. Global Meta-Nash 3D then combines issue-level alternatives through a composition-safe four-coordinate state: the two parties' additive utility contributions and the two common-shock-conditional log-survival contributions. The system-level reliability mixture is applied only after the conditional contributions have been aggregated, preserving the specified two-state common-shock structure during hierarchical pruning.

The input pipeline is conditioned on documentary evidence from the Stanford Material Contracts Corpus (MCC) and uses Pydantic V2 to validate scenario schemas, dimensions, constraints, and serialisation round trips. The generation pipeline processed 31,057 source contracts and produced 93,171 empirically conditioned semi-synthetic scenarios, containing 917,948 issue-node records and 4,516,249 coupling edges. All 93,171 generated scenarios passed the reported Pydantic round-trip validation. Private bargaining preferences, BATNA-related quantities, ZOPA parameters, and post-signing stress outcomes are generated or modelled rather than treated as observed contractual facts. The broader codebase also documents a modular structural-precedent retrieval component; it is separate from the AFT and Global Meta-Nash evaluation summarised in the current V2 manuscript.

The V2 optimisation experiment selected 1,000 scenarios (500 TRAIN and 500 TEST) and generated 20 controlled stress replications per scenario. In the held-out synthetic TEST ablation, M1 (the structural AFT baseline augmented with NDCAD) achieved the best point estimates across Brier score (0.010324), log loss (0.055818), ROC-AUC (0.679356), and PR-AUC (0.027546); adding sacrifice asymmetry in M2 did not improve these results. Global Meta-Nash 3D returned feasible full-vector incumbents in 94.8% of scenarios, while exhaustive discrete search completed in 5.3%. Fifty-three completed cases were independently checked against unbudgeted discrete references, and the independent validation suite passed 79 checks with zero failures and zero warnings.

The manuscript presents the mathematical formulation, implementation, experimental protocol, comparisons, and reproducibility boundaries. Feasible incumbents from budget-limited searches are not certified global optima. Reliability estimates and event metrics are conditional on the empirically conditioned semi-synthetic data-generating process; they do not establish predictive accuracy for observed contractual breaches and require validation against real contractual performance outcomes.


## Files

- `main.tex` — complete manuscript source, including the organised JAIR preamble, author metadata, structured abstract, equations, tables, and article body.
- `references.bib` — BibLaTeX bibliography database.
- `Figures/` — four external summary-figure PDFs referenced by `main.tex`.
- `SUBMISSION_NOTES.md` — author-facing submission and checklist notes.

## Build in Overleaf

1. Start from the official JAIR example project/template so that `jair.cls`, `acmart.cls`, `acmauthoryear.bbx`, `acmauthoryear.cbx`, and `acmdatamodel.dbx` are supplied by the JAIR author kit.
2. Copy `main.tex` and `references.bib` into the project root.
3. Upload the four PDF files listed in `Figures/README.md` into a folder named `Figures` beside `main.tex`.
4. Set the main document to `main.tex`, select pdfLaTeX, and use Biber for the bibliography.
5. Recompile from scratch.

The manuscript contains five figures in total: the architecture schematic is constructed with native LaTeX elements, while the four quantitative summary plots are external PDF assets. The 19 run-specific diagnostic plots remain in the frozen experiment output and are not embedded as figures in the manuscript.

## Scientific scope

This is a working research manuscript, not a statement of JAIR acceptance or publication. The optimisation experiment uses 1,000 selected scenarios (500 TRAIN, 500 TEST) from 93,171 empirically conditioned synthetic scenarios. Synthetic stress events are not observed contractual breaches. A feasible incumbent from a budget-limited search is not a certified global optimum; exhaustive discrete search completed in 5.3% of scenarios.

Before submission, complete the release, licensing, and hardware details identified in `SUBMISSION_NOTES.md` and the reproducibility checklist in the manuscript.
