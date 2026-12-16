# bactoGNN

An AI/ML-driven research project focused on predicting antibiotic resistance mechanisms in bacterial pathogens using genomic/transcriptomic data, machine learning, and computational biology.

## Repository Contents

- `genetic_algorithm.py` — Genetic Algorithm (GA) feature selection pipeline to identify minimal gene signatures across antibiotics (`CAZ`, `TOB`, `CIP`, `MNM`, `Colistin`).
- `AutoML_clf_run.ipynb` — AutoML model training and evaluation notebook.
- `Autosklearn_Installation_guide.ipynb` — Setup instructions for installing Auto-sklearn and dependencies.
- `GA_env.yml` — Conda environment specification (`PA_feats_GA`, Python 3.9) for running the Genetic Algorithm pipeline.
- `pseudomonas_expression-m.csv.zip` — Compressed *Pseudomonas aeruginosa* gene expression matrix.
- `pseudomonas_MIC.xlsx` — Phenotypic antibiotic resistance / MIC labels.

## Getting Started

1. **Set up the environment:**
   Use `GA_env.yml` to create the Conda environment (Python 3.9), and refer to `Autosklearn_Installation_guide.ipynb` for Auto-sklearn setup.

2. **Prepare the data:**
   Unzip `pseudomonas_expression-m.csv.zip` and convert it to `pseudomonas_expression-m.xlsx` (sheet `Sheet1`) before running `genetic_algorithm.py`.

3. **Run feature selection & model training:**
   - Run `genetic_algorithm.py` for GA-based gene signature selection.
   - Run `AutoML_clf_run.ipynb` to train and evaluate classifiers.

## Requirements

- Python 3.9
- Conda (see `GA_env.yml`)
