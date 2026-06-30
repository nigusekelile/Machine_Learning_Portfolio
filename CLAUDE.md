# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A portfolio of standalone ExploreAI Academy machine-learning exercises, one per Jupyter notebook (`1_*.ipynb` … `9_*.ipynb`). Notebooks are numbered in the order they were worked through and progress from regression → tree models → classification → NLP → image classification → clustering. There is no package, no build, and no shared library — each notebook is self-contained and uses scikit-learn / pandas / numpy / matplotlib.

## Two kinds of notebooks (read the first markdown cell to tell which)

- **Code challenge** (`*_Code_challenge`, `*_code_challenge`): graded submission notebooks. They contain `### START FUNCTION` / `### END FUNCTION` markers. **Only edit code between those markers, never rename the functions, and never add or remove cells** — the grader keys on cell and function structure, and violating this scores 0%. Some also embed `pytest` test cells (e.g. `!pytest validate_data.py -v`).
- **MCQ** (`*_MCQ`): practice/study notebooks for multiple-choice work. Freer to edit, but keep the existing structure unless asked otherwise.

## Data sources

Almost no data lives in the repo — notebooks pull from remote URLs at runtime (`https://raw.githubusercontent.com/Explore-AI/Public-Data/...`), so they need network access to run. Watch for inputs that are expected to exist locally and are **not** in the repo:

- `1_` and `4_` (Maji Ndogo regression): expect `Maji_Ndogo_farm_survey_small.db` (SQLite) and `sampled_field_df.csv` locally, plus helper modules `field_data_processor.py` and `validate_data.py` that are imported but not present.
- `6_` (image classification): expects the MNIST/Fashion-MNIST `*-idx*-ubyte.gz` files in the working directory.

If a notebook fails on a missing file or module, that dependency is external to the repo — don't try to reconstruct it from scratch; confirm with the user where it should come from.

## Running

```bash
jupyter lab          # or: jupyter notebook
```

Kernels vary by notebook (Python 3.10–3.11); there is no pinned environment or requirements file. Install deps ad hoc (`pip install scikit-learn pandas numpy matplotlib scipy jupyter sqlalchemy`). To run a graded notebook's tests, execute its embedded pytest cell or run `pytest <file>.py -v` against the validation script the notebook references.
