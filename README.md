# MultiNash — Hierarchical Multi-Issue Nash Bargaining with Weibull AFT

**Current research version:** 2.0.0  
**Author:** Oscar Alejandro Laos Medina  
**Affiliation:** TheseusSoft S.A.C.
**ORCID:** [0009-0002-4333-7183](https://orcid.org/0009-0002-4333-7183)  
**Research snapshot:** 11 December 2026

## Overview

MultiNash is a hierarchical computational architecture for multi-issue contractual bargaining that integrates bilateral Nash bargaining, local Pareto-frontier extraction, global Meta-Nash aggregation, and Weibull-based contractual reliability modelling.

The framework decomposes contractual agreements into bilateral bargaining subproblems, identifies locally non-dominated alternatives, and progressively aggregates them into global decision structures. Contractual reliability is incorporated as a third optimisation objective through issue-level Weibull accelerated failure-time (AFT) models and a series-system formulation with a common-shock mixture.

The architecture also includes a structured and validated input layer implemented with Pydantic, together with a modular structural precedent-retrieval component.

The experimental evaluation uses contractual evidence from the Stanford Material Contracts Corpus (MCC), covering 31,057 profiled contracts and 93,171 semi-synthetic scenarios. Results include an 18.31-fold speed improvement in Pareto-frontier extraction, a 2.795-fold speed improvement in incremental Meta-Nash aggregation, and an increase in precedent-retrieval query coverage from 60.83% to 87.50%.

The manuscript provides the mathematical formulation, implementation details, experimental comparisons, limitations, and reproducibility information. Contractual reliability estimates are conditional on the semi-synthetic data-generating process and require further validation using observed contractual performance outcomes.

## Current V2 research materials

- **[V2 Colab notebook](notebooks/MultiNash_v2_Empirically_Conditioned_Weibull_AFT_Hierarchical_MetaNash.ipynb)** — complete 14-cell workflow for source archive discovery, fingerprinting, MCC document processing, empirically conditioned scenario generation, Pydantic validation, Weibull AFT estimation, hierarchical Meta-Nash optimisation, and independent validation. Stored cell outputs were cleared to reduce repository size; execute the notebook to regenerate them.
- **[JAIR V2 manuscript](paper/v2/main.tex)** — LaTeX source.
- **[V2 bibliography](paper/v2/references.bib)** — BibLaTeX/Biber database.
- **[V2 manuscript build notes](paper/v2/README.md)** — Overleaf setup and figure/build requirements.
- **[JAIR submission notes](paper/v2/SUBMISSION_NOTES.md)** — author checklist and remaining submission actions.
- **[V2 validation summary](metadata/MULTINASH_V2_VALIDATION.md)** — run identifiers, quantitative results, and interpretation boundaries.
- **[V2 reproducibility notes](reproducibility/V2_REPRODUCIBILITY.md)** — data provenance, split design, seeds, runtime environment, and limits.

## V2 headline results

The empirical-conditioned generator produced 93,171 scenarios from 31,057 source contracts, with 917,948 issue-node records and 4,516,249 coupling edges. All 93,171 serialized scenarios passed the implemented Pydantic round-trip validation.

The optimization experiment used 1,000 selected scenarios (500 TRAIN and 500 TEST). The Global Meta-Nash 3D procedure returned feasible incumbents in 94.8% of scenarios; exhaustive discrete search completed in 5.3%. These are different outcomes: feasibility does not certify global optimality when the search budget is reached.

In the held-out synthetic TEST set, M1 (structural baseline plus NDCAD) had the best point estimates across Brier score, log loss, ROC-AUC, and PR-AUC. M2 adds sacrifice asymmetry but did not improve on M1. The validation suite recorded 79 passed checks, zero failures, and zero warnings.

All time-to-event observations are controlled synthetic stress outcomes, not observed contractual breaches. The MCC conditions the structure of the generated scenarios; private negotiation preferences, BATNA-related quantities, ZOPA boundaries, and stress-event outcomes remain modelled variables.

## Repository structure

- `notebooks/` — previous research notebook and the new V2 end-to-end notebook.
- `paper/v2/` — JAIR-formatted V2 manuscript, BibLaTeX bibliography, and build/submission notes.
- `paper/` — earlier preprint source, bibliography, PDF, and original figure assets.
- `metadata/` — source fingerprints and validation summaries.
- `reproducibility/` — environment, data-dependency, and replication notes.
- `CITATION.cff` — citation metadata for the V2 research snapshot.
- `LICENSE-STATUS.md` — licensing status of author-created materials and third-party data.
- `requirements-notebook.txt` — Python dependencies for the research notebook.

## Running the V2 notebook

The notebook is designed for Google Colab and mounts Google Drive. Obtain the Stanford MCC source archive independently, verify its hash and current licence terms, and place it at the path expected by the notebook or edit the documented path constants. The notebook does not bundle the raw MCC archive or the large generated scenario and Parquet datasets.

Run the cells in order. Source outputs have been cleared from the repository copy; rerunning the cells regenerates the discovery, processing, scenario, model, optimisation, and validation outputs. Some stages require substantial Google Drive storage and runtime resources.

## Building the V2 manuscript

Use the official JAIR Overleaf example/template. The JAIR class files (`jair.cls`, `acmart.cls`, and the accompanying JAIR bibliography style files) must come from the official JAIR author kit and should be retained unchanged. Copy `paper/v2/main.tex` into that template and upload `paper/v2/references.bib`. Use pdfLaTeX and Biber. The five manuscript figures are generated within LaTeX using TikZ/PGFPlots; no external image files are required by the current V2 source.

The older PDF under `paper/` belongs to the earlier preprint version; it is not the compiled V2 JAIR manuscript.

## Data, provenance, and licensing

The Stanford MCC is a third-party corpus. Its source files and large derived datasets are not included in this repository. Consult the official corpus documentation and current licence terms before downloading or redistributing source or derived material. The V2 pipeline preserves source fingerprints, archive lineage, grouped temporal splits, and field-level provenance.

No open-source licence has been assigned to the original MultiNash source code, notebook, manuscript, or other author-created materials. Unless an explicit licence is added, all rights to those materials are reserved. See [LICENSE-STATUS.md](LICENSE-STATUS.md). The repository being publicly visible does not itself grant a reuse licence.

## Citation

The V2 citation metadata is maintained in [CITATION.cff](CITATION.cff). No DOI is assigned to the working manuscript in this repository. Please do not cite the draft as a peer-reviewed or accepted JAIR publication.

## Scientific interpretation

The AFT and reliability evaluation is conditional on a controlled synthetic data-generating process. The two-state common-shock model assumes conditional independence across issue components and is not a general copula. The local decision domain is a 101-point discrete grid. A budget-limited global result is a feasible incumbent among evaluated candidates, not a certified global optimum. The manuscript reports these assumptions and limitations explicitly.
