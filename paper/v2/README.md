# MultiNash v2 — JAIR manuscript source

This folder contains the JAIR-formatted working manuscript for MultiNash v2.

- `main.tex` — manuscript source.
- `references.bib` — BibLaTeX/Biber bibliography.
- `SUBMISSION_NOTES.md` — author-facing submission and checklist notes.

## Build in Overleaf

1. Start from the official JAIR example project/template so that `jair.cls`, `acmart.cls`, `acmauthoryear.bbx`, `acmauthoryear.cbx`, and `acmdatamodel.dbx` are supplied by the JAIR author kit.
2. Replace the example `main.tex` with this folder's `main.tex`.
3. Upload `references.bib` beside `main.tex`.
4. Set the main document to `main.tex`, select pdfLaTeX, and use Biber for the bibliography.
5. Recompile from scratch.

The five manuscript figures are drawn directly in LaTeX using TikZ/PGFPlots; the current source does not require external image files in a `Figures/` directory. The original 19 run-specific diagnostic plots remain in the frozen experiment output and are not bundled here.

## Scientific scope

This is a working research manuscript, not a statement of JAIR acceptance or publication. The optimisation experiment uses 1,000 selected scenarios (500 TRAIN, 500 TEST) from 93,171 empirically conditioned synthetic scenarios. Synthetic stress events are not observed contractual breaches. A feasible incumbent from a budget-limited search is not a certified global optimum; exhaustive discrete search completed in 5.3% of scenarios.

Before submission, complete the release, licensing, and hardware details identified in `SUBMISSION_NOTES.md` and the reproducibility checklist in the manuscript.
