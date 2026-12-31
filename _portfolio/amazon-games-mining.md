---
title: "Large-Scale Text Mining on Amazon Video Game Reviews (2.5M Reviews)"
excerpt: "End-to-end data mining on 2.56M Amazon Video Games reviews and 85K products: leak-free asin-grouped CV, Linear SVM / BGE-small / negation-scope modeling, SHAP attribution, and a 4-view Streamlit dashboard."
collection: portfolio
order: 2
category: research
period: "Nov. 2026 · Team Lead"
tags:
  - Text Mining
  - Linear SVM & BGE
  - SHAP
  - Streamlit
teaser: "/images/projects/amazon/dashboard.png"
teaser_alt: "4-view linked Streamlit analytics dashboard for Amazon Video Games review mining"
repo: "https://github.com/blossom-rt/amazon-games-mining"
highlight: "2.56M reviews · 0.8635 Macro-F1 · 4-view dashboard"
---

An end-to-end large-scale data mining and NLP study on the Amazon Review Data (2018) Video Games subset, where I served as **team lead** responsible for the data governance pipeline, positive-review classification and representation experiments, one-click reproducibility (`run_all.py`), and the interactive analytics dashboard.

## Key Contributions

- **Data Governance & Leakage-Free Validation**: Parsed **2,565,349 reviews** and **84,819 raw product records** (71,911 deduplicated; **40,259 in-scope game products / 1,456,092 reviews** after excluding hardware, accessories, and DLC bundles), audited missingness mechanisms (83.44% price missingness), and built a **2.56M × 47** wide table (36 modeling features) with `asin`-grouped cross-validation so no product crosses folds.
- **Sentiment Classification, Dense Embeddings & Error Attribution**: Trained 4–5 star positive-review classifiers achieving **0.8635 5-fold OOF macro-F1** (**0.9837 PR-AUC**, **0.9569 ROC-AUC**) with Linear SVM (SGD), confirmed at **0.8642** under 10-fold replication (`p = 0.001953`). Modality ablation proved text alone (**0.8727**) outperforms combined text + metadata (**0.8635**). On all **1.456M in-scope reviews truncated to 300 characters**, BGE-small embeddings beat hashed TF-IDF (**0.8658 vs. 0.8197**, `p = 0.001953`), negation-scope features raised the baseline from **0.8689 to 0.8785**, and isotonic calibration reduced ECE from **0.088 to 0.00036**.
- **Reproducibility & 4-View Linked Dashboard**: Engineered a one-command `run_all.py` execution and artifact-validation pipeline (full 7-stage run in 847.3 s) alongside a **4-view linked Streamlit + Plotly dashboard** (Overview, Clusters, Time, Network) with dual synchronized sidebar filters.

## Visual Highlights

<figure class="project-figure">
  <img src="/images/projects/amazon/dashboard.png" alt="4-view linked Streamlit analytics dashboard overview for Amazon Video Games reviews" loading="lazy">
  <figcaption>Overview of the 4-view linked Streamlit analytics dashboard (Overview, Clusters, Time, Network) with sidebar filters for operational clusters and review years across 40,259 in-scope game products and 1.456M reviews.</figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/amazon/embedding-compare.png" alt="10-fold comparison of BGE-small dense embeddings versus hashed TF-IDF on 1.456M short reviews" loading="lazy">
  <figcaption>10-fold <code>asin</code>-grouped comparison on all 1.456M in-scope reviews truncated to 300 characters: BGE-small dense embeddings outperform hashed TF-IDF across Macro F1 (0.8658 vs. 0.8197, p = 0.001953), PR-AUC, and ROC-AUC.</figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/amazon/shap-attribution.png" alt="Per-sample SHAP feature attribution across false positive, false negative, and true positive review cases" loading="lazy">
  <figcaption>Per-sample SHAP value attribution across three error-analysis cases (false positive, false negative, and true positive), showing how latent text SVD components, summary length, and review vote features drive classification scores.</figcaption>
</figure>

## Repository

Pipeline code, bilingual documentation, static HTML dashboard, and CI checks: [blossom-rt/amazon-games-mining](https://github.com/blossom-rt/amazon-games-mining).
