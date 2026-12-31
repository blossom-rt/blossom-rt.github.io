---
title: "Machine Learning Course Experiments"
excerpt: "Two-part ML and deep learning lab suite: 5 classical classifiers on tabular pipeline corrosion data (97.47% SVM) plus an 871.5K-parameter PyTorch CNN reaching 99.58% on MNIST with an interactive Flask drawing web app."
collection: portfolio
order: 7
category: coursework
period: "Spring 2026 · Coursework"
tags:
  - PyTorch CNN
  - MNIST
  - Flask Web App
  - scikit-learn
teaser: "/images/projects/ml/mnist-webapp-preview.png"
teaser_alt: "Interactive Flask web demo for handwritten digit recognition showing drawing canvas, 28x28 centered input preview, and 10-class probabilities"
repo: "https://github.com/blossom-rt/ml_experiments"
highlight: "99.58% MNIST Test Acc (871.5K CNN) · Live Flask Drawing App"
---

A two-part machine learning and deep learning laboratory repository from the sophomore spring semester, pairing classical supervised learning with a PyTorch convolutional neural network and an interactive browser-based inference demo.

## Experiment 1: Classical Classification Pipeline (`part1/`)

- Benchmarked **SVM (RBF)**, **Gradient Boosting**, **Random Forest**, **KNN**, and **Decision Tree** on the 10,292-sample, 8-feature pipeline corrosion dataset (`CR > 0.211` binary classification, 70/30 stratified split).
- Automated baseline evaluation, 5-fold `GridSearchCV` tuning, model persistence (`pickle`), and 12+ diagnostic plots (accuracy comparison, confusion matrices, ROC/PR curves, radar charts, and feature importance), lifting RBF-SVM accuracy from **95.79% to 97.47%** (ROC-AUC **0.9881**).

## Experiment 2: MNIST Handwritten Digit CNN & Web Demo (`part2/`)

- **Architecture (`ImprovedCNN`, 871,530 parameters)**: Two double-convolution blocks (`1→32→32` and `32→64→64` with `BatchNorm2d`, ReLU, `MaxPool2d`, and `Dropout(0.25)`) followed by `FC(3136→256) + BatchNorm1d + ReLU + Dropout(0.5) → FC(256→10)`.
- **Training & Verified Results**: Trained for 10 epochs on MNIST (60,000 train / 10,000 test) with `RandomRotation(±10°)` + `RandomAffine(±10% translation)`, Adam (`lr=0.001`), `ReduceLROnPlateau(factor=0.5, patience=2)`, and TensorBoard logging. The saved checkpoint achieves **99.58% test accuracy (9,958 / 10,000)** and **0.0118 test cross-entropy loss**.
- **Interactive Flask Web Demo (`part2/webapp/`)**: Supports mouse/touch canvas drawing (auto-inference 260 ms after stroke), image upload/drag-and-drop/`Ctrl+V` paste, and random MNIST test sampling. Replicates MNIST's original preprocessing — stroke bounding-box cropping, aspect-preserving 20×20 scaling, center-of-mass centering in 28×28, and automatic background inversion — returning real-time predictions, the exact 28×28 model input preview, and 10-class probability bars (~20–31 ms on GPU).
- **Engineering**: Custom IDX binary loader with `struct` fallback (`load_mnist.py`), standalone CLI inference (`predict_digit.py`), and `unittest` suites (`tests/test_part1.py`, `tests/test_part2.py`).

## Visual Highlights

<figure class="project-figure">
  <img src="/images/projects/ml/mnist-webapp-preview.png" alt="Flask handwritten digit recognition web interface displaying a drawn digit 7, centered 28x28 model preview, and 100% confidence bar" loading="lazy">
  <figcaption>Interactive PyTorch + Flask web demo showing the freehand drawing canvas, automatic inversion and center-of-mass 28×28 preprocessing preview, 10-class probability bars, and GPU inference latency.</figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/ml/mnist-training-curves.png" alt="Two-panel plot of ImprovedCNN cross-entropy loss and MNIST test accuracy across 10 epochs reaching 99.58%" loading="lazy">
  <figcaption>Verified 10-epoch training and test cross-entropy loss (left) and MNIST test accuracy (right) from TensorBoard logs, showing ReduceLROnPlateau LR decay at epoch 8 and peak accuracy of 99.58% (9,958 / 10,000) at epoch 10.</figcaption>
</figure>

## Repository

Source code, training scripts, unit tests, and Flask web demo: [blossom-rt/ml_experiments](https://github.com/blossom-rt/ml_experiments).
