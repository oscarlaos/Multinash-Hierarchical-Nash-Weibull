# Reproducibility notes

## Manuscript build

The paper is authored in LaTeX and uses `natbib` with the `plainnat` bibliography style. The source file, BibTeX database, and three figure assets are colocated in `paper/`. See the root README for the build commands.

The source was compiled in a TeX Live environment with `pdflatex` and `bibtex8`. The bibliography build resolved all citation keys and produced 27 bibliography items. The resulting PDF contains 58 pages. This is a build check, not an independent replication of the numerical experiments described in the manuscript.

## Notebook runtime

The accompanying notebook is written for Python 3 and Google Colab. It uses Google Drive mounting and expects the external MCC archive to be available in the configured Drive location. It installs or imports packages within its cells, including Pydantic v2 and PyArrow, and uses common scientific Python libraries for data processing, modelling, and diagnostics.

A non-exhaustive package list is provided in `requirements-notebook.txt`. Google Colab-specific modules are supplied by the Colab runtime and are not listed as ordinary pip dependencies.

## Data dependencies

The raw Stanford MCC archives are not included. The user must obtain them from the official corpus distribution, verify their licence, and configure the notebook's source paths. Results generated from Monte Carlo or other semi-synthetic procedures must remain labelled as generated data; they must not be reported as observed negotiations or observed contractual performance.

## Reproducibility boundaries

The notebook preserves an experimental workflow and includes environment-specific Drive references. Exact reruns may depend on source archive versions, their checksums, Colab runtime state, package versions, random seeds, and externally stored manifests. Record these details when reproducing a particular experiment. The repository does not claim that a fresh execution of the entire notebook has been performed as part of this packaging step.
