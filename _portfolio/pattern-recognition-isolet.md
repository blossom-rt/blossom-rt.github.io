---
title: "Error Structure & Representation Redundancy in Isolated-Letter Speech Recognition (UCI ISOLET)"
excerpt: "Independent diagnostic study on speaker-disjoint UCI ISOLET: kernel-width normalization, McNemar testing, and vowel-group error attribution (96.02% → 99.42% on 8 vowel groups)."
collection: portfolio
order: 3
category: research
period: "Oct. – Nov. 2026 · Independent"
tags:
  - Pattern Recognition
  - Kernel Methods
  - Statistical Testing
  - Python
teaser: "/images/projects/isolet/error-structure.png"
teaser_alt: "UCI ISOLET vowel-group confusion matrix and LDA centroid distance versus confusion scatter plot"
repo: "https://github.com/blossom-rt/pattern-recognition-isolet"
highlight: "~80% intra-vowel errors · 96.02% → 99.42% on 8 groups"
---

An independent pattern recognition study investigating why classification accuracy on the official speaker-disjoint UCI ISOLET benchmark (7,797 utterances, 617 acoustic features, 26 English letters, 6,238 train / 1,559 test) consistently plateaus near 96% regardless of feature transform or classifier family.

## Key Contributions

- **Ruling Out Feature & Classifier Capacity Bottlenecks**: Evaluated a 7-representation × 5-classifier matrix and a **9-member heterogeneous hard-voting ensemble** (96.34% / 57 errors vs. 96.79% / 50 errors for 5-fold CV-tuned RBF-SVM; McNemar `p = 0.17`, non-significant). Pairwise error Jaccard similarity among Linear SVM, RBF-SVM, and MLP reached **0.51–0.58**, showing models fail on the same hard utterances.
- **Dimension-Invariant RBF Kernel Normalization**: Proved that the apparent gain of PCA-170 + RBF-SVM (53 vs. 62 errors) was a **kernel-scale artifact** caused by scikit-learn's `gamma='scale'` drifting with feature dimension. Normalizing bandwidth via the training-set median squared pairwise distance brought raw 617D features to the same **50-error** level (**96.79%**), backed by leakage-free training-set 5-fold CV and paired McNemar tests.
- **Vowel-Group Error Attribution & Collapse Intervention**: Across three distinct classifier families, **~80%** of all errors fall inside the same vowel group (Minimum Distance **78.0%**, 1-NN **81.8%**, RBF-SVM **81.5%**). Across all 325 letter pairs, LDA centroid distance correlates negatively with confusion count (Spearman `ρ = −0.408`, `p = 1.83 × 10⁻¹⁴`), with intra-group pairwise confusion **16.0× higher** than cross-group. Collapsing the 26 letters into **8 vowel groups** lifted RBF-SVM accuracy from **96.02% to 99.42%** (and 1-NN from **88.58% to 98.33%**), isolating intrinsic phonetic separability as the core bottleneck.

## Visual Highlights

<figure class="project-figure">
  <img src="/images/projects/isolet/dims-vs-accuracy.png" alt="PCA versus LDA dimensionality sweep on 1-NN and Linear SVM test accuracy" loading="lazy">
  <figcaption>Feature dimensionality sweep comparing supervised LDA against unsupervised PCA on 1-NN (a; 15D LDA surpasses the 617D baseline of 88.58%) and Linear SVM (b; 617D baseline of 96.02%).</figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/isolet/error-structure.png" alt="Vowel-group confusion matrix and LDA centroid distance versus pairwise confusion scatter" loading="lazy">
  <figcaption>Vowel-group confusion matrix concentrating errors within the /i:/ and /ɛ/ groups (a) and pairwise LDA centroid distance versus confusion count across all 325 letter pairs (b; Spearman ρ = −0.41, highlighting M–N, B–E, and P–T).</figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/isolet/pca2d-centroids.png" alt="2D PCA projection of ISOLET samples with 26 letter centroids colored by 8 vowel groups" loading="lazy">
  <figcaption>2D PCA projection of ISOLET samples with all 26 letter centroids color-coded by 8 vowel groups, illustrating the tight acoustic clustering of /i:/ letters (B, C, D, E, G, P, T, V, Z).</figcaption>
</figure>

## Repository

Full experiment suite, bilingual math notes, cross-script consistency verifier (`verify_all.py`), and one-click reproduction: [blossom-rt/pattern-recognition-isolet](https://github.com/blossom-rt/pattern-recognition-isolet).
