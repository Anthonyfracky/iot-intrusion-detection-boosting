# IoT Intrusion Detection with Boosting Ensemble Learning

This repository contains the source code accompanying the manuscript
**"Enhancing IoT Intrusion Detection Through High-Performance Boosting Ensemble Learning on Large-Scale Network Traffic Datasets"** submitted to *Scientific Reports*.

The code reproduces the preprocessing pipeline, model training and evaluation reported in the paper. Both binary classification (Benign vs. Malicious) and multiclass classification (by attack type) tasks are covered on the real-world **Aposemat IoT-23** dataset.

## Dataset

The experiments use the Aposemat IoT-23 dataset (Stratosphere Laboratory, Czech Technical University in Prague).

- Project page: https://www.stratosphereips.org/datasets-iot23
- Direct download of the labeled Zeek files (the files expected by this pipeline) is provided on the project page.

After downloading, place the labeled CSV files (one per capture, comma-separated, as published by Stratosphere) into a local `data/` directory before running the scripts below.

## Repository structure

```
├── data_agregator.py                 # Merges all raw labeled CSVs into data/dataset.csv
├── data_preprocessing.py             # Preprocessing pipeline for binary classification
├── data_preprocessing_multiclass.py  # Preprocessing pipeline for multiclass classification
├── data_analisys.py                  # Exploratory data analysis / dataset diagnostics
├── model_train.py                    # Binary classification models (CV and train/test)
├── model_train_multiclass.py         # Multiclass classification models (train/test)
├── requirements.txt                  # Pinned Python dependencies
├── .gitignore
└── README.md
```

## Installation

Requires Python 3.10+.

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

pip install -r requirements.txt
```

## Reproducing the experiments

### 1. Prepare the raw data

Place the labeled CSV files from the Aposemat IoT-23 dataset into a local `data/` directory at the repository root.

### 2. Aggregate raw files into a single dataset

```bash
python data_agregator.py
```

Produces `data/dataset.csv` (pipe-delimited after later steps, see below — this step still writes CSV with the original delimiter).

### 3. Preprocessing

- **Binary classification** — drops rows with missing values in critical columns, consolidates all `Malicious-*` subtypes into a single `Malicious` label:

  ```bash
  python data_preprocessing.py
  ```

  Output: `data/data_upd.csv` (pipe-delimited).

- **Multiclass classification**:

  ```bash
  python data_preprocessing_multiclass.py
  ```

  Output: `data/dataset_upd_multiclass.csv` (pipe-delimited).

### 4. (Optional) Dataset analysis

```bash
python data_analisys.py
```

Produces `analysis_results_full.txt` (summary report) and `visualizations/class_distribution.png`.

### 5. Train and evaluate models

- **Binary classification** — 5-fold stratified cross-validation by default (toggle `use_cv` in `main()` to switch to an 80/20 train/test split):

  ```bash
  python model_train.py
  ```

  Outputs are written to `confusions/` (confusion matrices and feature-importance plots for the train/test mode).

- **Multiclass classification** — stratified 80/20 train/test split:

  ```bash
  python model_train_multiclass.py
  ```

  Outputs are written to `confusions_multiclass/`: normalized confusion matrices per model and an `all_models_report.txt` summary.


## Models

| Task        | Models                                                                                 |
|-------------|----------------------------------------------------------------------------------------|
| Binary      | Logistic Regression, Naive Bayes, Random Forest, AdaBoost, XGBoost, LightGBM           |
| Multiclass  | Naive Bayes, Random Forest, AdaBoost, XGBoost, LightGBM                                |


## Hardware used for the reported experiments

- CPU: AMD Ryzen 7 4800HS (8 cores / 16 threads)
- RAM: 16 GB
- OS: Windows
- GPU: not used

## Citation

If you use this code, please cite the accompanying manuscript (reference will be added after publication).