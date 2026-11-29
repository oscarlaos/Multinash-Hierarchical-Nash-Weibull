# MultiNash — Hierarchical Nash–Weibull Algorithm for Multi-Issue Bargaining

**Preprint version:** 1.0  
**Author:** Oscar Alejandro Laos Medina  
**Affiliation:** TheseusSoft S.A.C., Peru  
**Corresponding author:** ceo@theseusoft.com  
**ORCID:** [0009-0002-4333-7183](https://orcid.org/0009-0002-4333-7183)  
**Date:** 29 November 2026

## Overview

This repository accompanies the preprint *Hierarchical Nash–Weibull Algorithm for Multi-Issue Bargaining: Local-to-Global Nash Optimization for Multi-Issue Contracts with Weibull-Based Reliability and Structured Inputs*.

MultiNash is presented as a hierarchical computational architecture that connects bilateral Nash bargaining subproblems, local Pareto-frontier extraction, global Meta-Nash aggregation, Weibull accelerated failure-time (AFT) modelling, common-shock series-system reliability, and optional structural precedent retrieval. The manuscript distinguishes established theoretical foundations from the implementation-specific procedures and from results obtained using semi-synthetic data.

The repository preserves the manuscript, its BibTeX database, the figure assets required to rebuild the PDF, and the accompanying research notebook used for Stanford Material Contracts Corpus (MCC) archive discovery, fingerprinting, structural processing, semi-synthetic scenario generation, and subsequent diagnostics.

## Repository structure

```text
MultiNash-Hierarchical-Nash-Weibull/
├── README.md
├── CITATION.cff
├── LICENSE-STATUS.md
├── UPLOAD_TO_GITHUB.md
├── .gitignore
├── paper/
│   ├── main.tex
│   ├── MultiNash_References.bib
│   ├── Hierarchical_Nash_Weibull_Algorithm_for_Multi_Issue_Bargaining.pdf
│   ├── 1.png
│   ├── 2.png
│   └── 3.png
├── notebooks/
│   └── Hierarchical_Nash_Weibull_Algorithm_for_Multi_Issue_Bargaining.ipynb
├── reproducibility/
│   └── REPRODUCIBILITY.md
├── requirements-notebook.txt
└── metadata/
    └── SHA256SUMS
```

## Read the paper

The compiled preprint is available at:

`paper/Hierarchical_Nash_Weibull_Algorithm_for_Multi_Issue_Bargaining.pdf`

The LaTeX source is `paper/main.tex`. Its bibliography database is `paper/MultiNash_References.bib`; the three figure files (`1.png`, `2.png`, and `3.png`) are kept beside the source because the manuscript references them by filename.

## Rebuild the manuscript

Use a TeX Live installation with `pdflatex`, BibTeX, and the packages loaded in the preamble. From the `paper/` directory, run:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Alternatively, with `latexmk` configured to run BibTeX:

```bash
latexmk -pdf main.tex
```

The bibliography uses `plainnat` and `natbib`. All citation keys in the committed source have a matching entry in `MultiNash_References.bib`; the checked source contains 27 unique citation keys and 27 unique bibliography entries.

## Research notebook

The notebook in `notebooks/` is an archival research workflow rather than a self-contained demonstration with the source corpus bundled. It includes stages for MCC archive discovery and fingerprinting, document/metadata processing, empirically conditioned semi-synthetic generation, schema validation, retrieval diagnostics, and scalability analysis.

The notebook is designed around a Google Colab environment and mounts Google Drive. Its configured paths and source-archive locations must be adapted to the researcher's own environment. Run it only after confirming that the required MCC source files are available and that their licence conditions permit the intended use. See [`reproducibility/REPRODUCIBILITY.md`](reproducibility/REPRODUCIBILITY.md).

## Data, provenance, and licensing

The Stanford Material Contracts Corpus is an external source. The manuscript and the accompanying notebook identify the corpus as licensed under **CC BY-NC-SA 4.0** and refer users to the corpus maintainers for commercial-use questions. The corpus itself, its source archives, and any restricted derived materials are **not included** in this repository. Obtain the data from the official source and independently confirm the applicable licence and redistribution conditions before reuse.

No open-source licence has been assigned to the MultiNash manuscript, notebook, or other original materials in this repository. See [`LICENSE-STATUS.md`](LICENSE-STATUS.md). Do not interpret the corpus licence as a licence for the author's original work.

## Citation

Please cite the preprint as:

> Laos Medina, O. A. (2026). *Hierarchical Nash–Weibull Algorithm for Multi-Issue Bargaining: Local-to-Global Nash Optimization for Multi-Issue Contracts with Weibull-Based Reliability and Structured Inputs* (Preprint version 1.0). TheseusSoft S.A.C., Peru.

Machine-readable citation metadata is provided in [`CITATION.cff`](CITATION.cff). No DOI is assigned in this archive.

## Scope and interpretation

The empirical evaluation described in the manuscript uses semi-synthetic scenarios conditioned on the MCC. Generated negotiation attributes and event outcomes must not be represented as observed historical negotiations or observed contractual breaches. Reliability estimates are conditional on the specified data-generating process, model specification, and dependence assumptions. The manuscript discusses these limitations and identifies external validation using institutional performance histories as future work.

## Repository status

This archive is prepared as a versioned research release for GitHub. Before making it public, review data access, the notebook's environment-specific paths, and the licensing status of the author's original materials. The recommended initial visibility is **private** until that review is complete.
