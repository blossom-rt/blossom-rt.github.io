---
title: "Oil & Gas Pipeline Corrosion Defect Detection"
excerpt: "Comparative ML and deep learning benchmark on 10,292 oil-well production records (8 features): 5 tuned classical classifiers vs. Deep MLP and TabNet, with RBF-SVM reaching 97.47% accuracy and Deep MLP achieving 0.9885 ROC-AUC."
collection: portfolio
order: 5
category: research
period: "Spring 2026 · Course Project"
tags:
  - scikit-learn
  - PyTorch
  - TabNet
  - Tabular ML
teaser: "/images/projects/pipeline/svm-vs-dl.png"
teaser_alt: "Accuracy, F1-Score, and ROC-AUC comparison of tuned RBF-SVM against Deep MLP and TabNet"
repo: "https://github.com/blossom-rt/oil-gas-pipeline-corrosion-detection-ml"
highlight: "97.47% Acc (RBF-SVM) · 0.9885 ROC-AUC (Deep MLP) · 7 Models"
---

A comprehensive comparative modeling study for **Fundamentals of Artificial Intelligence**, reproducing the classical benchmark of Aljameel et al. (*Computation*, 2022; [DOI: 10.3390/computation10080138](https://doi.org/10.3390/computation10080138)) and extending its deep learning future work on binary oil and gas pipeline corrosion rate classification (`CR > 0.211` vs. `CR ≤ 0.211`).

## Dataset & Experimental Setup

- **Dataset**: **10,292 samples** across **8 numerical oil-well production features** — wellhead temperature (°C), wellhead pressure (psi), natural gas production (`MMCFD- gas`), oil production (`BOPD`), water production (`BWPD`), basic sediment and water (`BSW %`), `CO2 mol. (%)` (25 °C, 1 atm), and gas specific gravity (`Gas Grav.`), sourced from the AIIP Capstone synthetic/augmented pipeline leakage dataset (`seed=42`, regression-imputed target; no upstream license).
- **Phase 1 (Classical ML)**: 70/30 stratified train/test split (7,204 train / 3,088 test) followed by train-only `MinMaxScaler` fitting (improving on the original paper's pre-split scaling), default-parameter baselines, and 5-fold `GridSearchCV` hyperparameter optimization wrapped in a `Pipeline` so each CV fold scales independently.
- **Phase 2 (Deep Learning)**: Shares the exact 3,088-sample test set from Phase 1 and splits 15% of the remaining 70% pool into validation, yielding an effective **59.5% / 10.5% / 30%** (6,123 / 1,081 / 3,088) train/validation/test split with train-only `MinMaxScaler` and fixed random seed `42` (early stopping and `ReduceLROnPlateau` strictly isolated to the validation set). **Deep MLP** uses 5 hidden layers `[256, 256, 128, 128, 64]` with BatchNorm, ReLU, Dropout(0.3), 2 residual blocks, AdamW, and gradient clipping; **TabNet** uses `n_d=16`, `n_a=16`, and `n_steps=3` sequential attention steps.
- **Interpretability & Limitations**: Both Random Forest (`CO2 mol. (%)`: 0.2064, `Wellhead Press`: 0.1861) and TabNet (`Wellhead Press`: 0.1790, `CO2 mol. (%)`: 0.1678) identify the same top two corrosion predictors. Because the underlying dataset is largely synthetic/augmented with high class separability, metrics reflect performance on this benchmark distribution rather than field-measured pipelines.

## Benchmark Results

| Model | Baseline Acc. | Tuned Acc. | Weighted F1 | ROC-AUC |
| --- | :---: | :---: | :---: | :---: |
| **SVM (RBF)** (`C=1000, γ=0.1`) | 95.82% | **97.47%** | **0.9747** | 0.9881 |
| **Deep MLP** (5-layer Residual) | — | 96.18% | 0.9618 | **0.9885** |
| **TabNet** (`n_steps=3`) | — | 92.81% | 0.9281 | 0.9786 |
| **Gradient Boosting** (`lr=0.2, depth=5`) | 87.76% | 92.68% | 0.9268 | 0.9761 |
| **Random Forest** (`n_estimators=200`) | 90.22% | 90.45% | 0.9045 | 0.9697 |
| **KNN** (`k=31, manhattan, distance`) | 85.85% | 90.28% | 0.9027 | 0.9646 |
| **Decision Tree** (`gini, depth=10`) | 82.35% | 83.19% | 0.8320 | 0.8475 |

## Visual Highlights

<figure class="project-figure">
  <img src="/images/projects/pipeline/svm-vs-dl.png" alt="Side-by-side Accuracy, F1-Score, and ROC-AUC comparison of RBF-SVM, Deep MLP, and TabNet" loading="lazy">
  <figcaption>Head-to-head comparison of the top classical classifier (RBF-SVM: 97.47% Acc, 0.9881 ROC-AUC) against Deep MLP (96.18% Acc, 0.9885 ROC-AUC) and TabNet (92.81% Acc, 0.9786 ROC-AUC).</figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/pipeline/roc-auc-tuned.png" alt="Post-tuning ROC-AUC curves for five classical machine learning classifiers" loading="lazy">
  <figcaption>Post-tuning ROC-AUC curves for all five classical ML models after 5-fold GridSearchCV, with RBF-SVM reaching 0.9881 AUC ahead of Gradient Boosting (0.9761) and Random Forest (0.9697).</figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/pipeline/tabnet-feature-importance.png" alt="TabNet global feature importance bar chart and three-step feature attention heatmap" loading="lazy">
  <figcaption>TabNet global feature importance (left) and per-step sparse attention masks across the three decision steps (right), highlighting wellhead pressure (0.1790) and CO₂ molar percentage (0.1678) as dominant drivers.</figcaption>
</figure>

## Engineering & Repository

Includes serialized model and scaler artifacts (`pickle`), reproducible evaluation scripts, automated visualization export, and `unittest` metric coverage: [blossom-rt/oil-gas-pipeline-corrosion-detection-ml](https://github.com/blossom-rt/oil-gas-pipeline-corrosion-detection-ml).
