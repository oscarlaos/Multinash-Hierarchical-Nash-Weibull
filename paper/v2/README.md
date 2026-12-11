# MultiNash v2 — JAIR manuscript source

## Project description

MultiNash is a hierarchical computational architecture for multi-issue contractual bargaining that integrates bilateral Nash bargaining, local Pareto-frontier extraction, global Meta-Nash aggregation, and Weibull-based contractual reliability modelling.

The framework decomposes contractual agreements into bilateral bargaining subproblems, identifies locally non-dominated alternatives, and progressively aggregates them into global decision structures. Contractual reliability is incorporated as a third optimisation objective through issue-level Weibull accelerated failure-time (AFT) models and a series-system formulation with a common-shock mixture.

The architecture also includes a structured and validated input layer implemented with Pydantic, together with a modular structural precedent-retrieval component.

The experimental evaluation uses contractual evidence from the Stanford Material Contracts Corpus (MCC), covering 31,057 profiled contracts and 93,171 semi-synthetic scenarios. Results include an 18.31-fold speed improvement in Pareto-frontier extraction, a 2.795-fold speed improvement in incremental Meta-Nash aggregation, and an increase in precedent-retrieval query coverage from 60.83% to 87.50%.

The manuscript provides the mathematical formulation, implementation details, experimental comparisons, limitations, and reproducibility information. Contractual reliability estimates are conditional on the semi-synthetic data-generating process and require further validation using observed contractual performance outcomes.

This directory contains the current JAIR-formatted working manuscript for MultiNash v2.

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
