# Metabolic Syndrome Detection with Random Forest and XGBoost

**Author:** Seshu Parvathaneni · **Student ID:** 25042114

This repository contains two complete, runnable notebooks for the MLNN individual assignment. Both clean the provided screening dataset, explore it, then train, tune and evaluate a **Random Forest** and an **XGBoost** classifier at two train/test split fractions. One notebook was developed with **ChatGPT** and the other with **Claude**, so that the two generative AI tools can be compared on data modification, model implementation and final performance.

| Notebook | Open in Colab |
|---|---|
| `seshu_parvathaneni_25042114_chatgpt_code.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/MLNN-metabolic-syndrome-classification/blob/main/seshu_parvathaneni_25042114_chatgpt_code.ipynb) |
| `seshu_parvathaneni_25042114_claude_code.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-GITHUB-USERNAME/MLNN-metabolic-syndrome-classification/blob/main/seshu_parvathaneni_25042114_claude_code.ipynb) |

## Repository contents

| Path | Description |
|---|---|
| `seshu_parvathaneni_25042114_chatgpt_code.ipynb` | ChatGPT-developed notebook (integer sections, executed with outputs) |
| `seshu_parvathaneni_25042114_claude_code.ipynb` | Claude-developed notebook (lettered sections, executed with outputs) |
| `MLNN_assignment_data_2026A.xlsx` | The dataset provided with the assignment (sheet `Data`, header on row 2) |
| `requirements.txt` | Python dependencies |
| `figures/` | Every figure produced by the two notebooks (`chatgpt_*`, `claude_*`) |
| `report/` | The submitted report (`.docx` and `.pdf`) |
| `genai_chats/` | PDF exports of the ChatGPT and Claude sessions (all prompts and outputs, including the Claude prompts used for refining the code and drafting the report) |

## How to run

**Google Colab (no setup).** Click a badge above. When the notebook opens, upload `MLNN_assignment_data_2026A.xlsx` into the session (Files panel), then choose *Runtime → Run all*. Alternatively, clone the repository in the first cell:

```python
!git clone https://github.com/YOUR-GITHUB-USERNAME/MLNN-metabolic-syndrome-classification.git
%cd MLNN-metabolic-syndrome-classification
```

**Locally (Python 3.10 or newer).**

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/MLNN-metabolic-syndrome-classification.git
cd MLNN-metabolic-syndrome-classification
pip install -r requirements.txt
jupyter notebook
```

Each notebook finds the dataset automatically if it sits in the repository root, in a `data/` folder, or in `/content/`, and installs any missing package in its first cell. A full run takes about three minutes on a two-core machine. Every figure is written to `figures/` and every results table to `results/` (both created on first run).

## Pipeline

1. **Audit:** profile every column and the text formats it contains.
2. **Repair, do not discard:** parse unit-tagged numbers (`148 mg/dL`), comma decimals (`43,1`) and quoted values (`"0.627"`); map ten outcome spellings to 0/1. Genuine absences (`?`, `missing`, `zero`, `-999`), biologically impossible zeros and out-of-range values (age −25 and 500) become missing, but their rows are kept. Eight exact duplicate patients are removed. **768 of 776 rows are modelled**, against 356 if mis-formatted values were simply dropped.
3. **EDA:** missingness, class balance (1.87 : 1), feature distributions by class, correlation matrix.
4. **Leakage-safe pipeline:** `IterativeImputer(BayesianRidge)`, bounded to physiological ranges, followed by the classifier, so the imputer is fitted on training folds only. Class imbalance is handled with `class_weight="balanced"` and `scale_pos_weight`.
5. **Two split fractions:** stratified 85/15 and 70/30, seed 59.
6. **Tuning:** `HalvingGridSearchCV` scored on **recall**, run separately on each split's training fold, with regularisation axes to control overfitting.
7. **Evaluation:** test metrics, 5 × 5 repeated cross-validation, Wilson 95% intervals, confusion matrices, ROC and precision-recall curves, a threshold sweep, learning curves, metrics per boosting round with early stopping, Random Forest out-of-bag convergence, permutation importance and an error analysis.

## Headline results (70/30 held-out test fold)

| Build | Model | Recall | Precision | F1 | ROC-AUC | Repeated-CV recall |
|---|---|---|---|---|---|---|
| ChatGPT | Random Forest | 0.815 | 0.660 | 0.729 | 0.887 | 0.735 ± 0.075 |
| ChatGPT | XGBoost | **0.827** | 0.644 | 0.724 | 0.875 | 0.723 ± 0.070 |
| Claude | Random Forest | 0.790 | 0.703 | 0.744 | 0.878 | 0.703 ± 0.084 |
| Claude | XGBoost | **0.827** | 0.663 | 0.736 | 0.871 | 0.726 ± 0.073 |

Tuned XGBoost reaches the highest recall (67 of 81 positive patients, 95% Wilson CI 0.731–0.894). Random Forest is the more precise model. The differences between the two algorithms lie within the confidence intervals. Glucose, BMI and age are the most important features.

## Where each report figure comes from

Every panel in the report is a figure produced by one of the notebooks (saved in `figures/` when the notebook runs):

| Report figure | Panels and source notebook figure |
|---|---|
| Figure 1 | (a) `claude_fig01_cell_repairs` · (b) `chatgpt_fig01_missingness` · (c) `claude_fig03_class_balance` |
| Figure 2 | (a) `chatgpt_fig04_boxplots_by_class` · (b) `claude_fig06_correlation` |
| Figure 3 | (a) `claude_fig09_confusion_matrices` (70/30 row) · (b) `claude_fig10_roc_pr` |
| Figure 4 | (a) `claude_fig14_xgb_convergence` · (b) `chatgpt_fig11_rf_oob` · (c) `chatgpt_fig10_learning_curves` |
| Figure 5 | (a) `claude_fig15_permutation_importance` · (b) `claude_fig16_error_profile` |

## Reproducibility

All randomness is seeded with `SEED = 59`. Results were produced in Google Colab with Python 3.10 and the package versions in `requirements.txt`. Other versions of scikit-learn or XGBoost can shift individual scores in the second or third decimal place, because tree construction and the halving schedule depend on library internals; the conclusions do not change.

## Use of generative AI

The two notebooks were developed from four consolidated prompts per tool, written by the author; no text from the assignment brief was pasted into either tool. The submitted notebooks combine each tool's output with the author's own corrections: per-split tuning, duplicate and range checks, a bounded imputer inside the pipeline, regularised grids, and repeated cross-validation. These are discussed in Sections 5 and 6 of the report. The full chat transcripts are in `genai_chats/`.
