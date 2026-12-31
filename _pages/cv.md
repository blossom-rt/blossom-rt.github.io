---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **B.Eng. in Data Science and Big Data Technology**, [College of Mathematics, Physics and Artificial Intelligence](https://www.cupk.edu.cn/szxy/), [China University of Petroleum-Beijing at Karamay](https://www.cupk.edu.cn/) *(Sept. 2024 – Present)*

Research & Selected Projects
======
* **Dec. 2026: Quantile Safety-Margin Planning and Shrinking-Horizon Rolling Dispatch for Grid-Connected Microgrids** *(Independent)*
  * Built a strictly causal forecasting + newsvendor critical-quantile + heteroscedastic dynamic Quantile-MPC framework for high-PV microgrids (10-min intervals, bidirectional lossy storage, 0.5×/1.5×/5× asymmetric penalties).
  * Proved via KKT complementary slackness that simultaneous charging/discharging is excluded without binary variables when round-trip efficiency < 1, preserving a pure LP solved by HiGHS in 11.9 ms (day-ahead) / 113.5 ms (rolling) per day.
  * Across 334 days, 4-epoch rolling Quantile-MPC saved ¥1.024M (−7.03%) in electricity costs and reduced emergency purchases by 64.06%; outperformed full Linear Decision Rules (5.84% vs. 11.29% regret) with ~126× speedup, Shapley attribution (18:00 slot contributing 91.90%), and a 47,096-item zero-error physical audit.
  * [Details](/portfolio/microgrid-quantile-mpc-dispatch/) · [Code](https://github.com/blossom-rt/microgrid-quantile-mpc-dispatch)

* **Nov. 2026: Large-Scale Text Mining on Amazon Video Game Reviews (2.5M Reviews)** *(Team Lead)*
  * Parsed 2.56M reviews and 85K product records into a 2.56M × 47 modeling table (36 features) with `asin`-grouped cross-validation to prevent leakage.
  * Achieved 0.8635 5-fold OOF macro-F1 (0.9837 PR-AUC) on 4-star+ classification with Linear SVM; on all 1.456M in-scope reviews truncated to 300 chars, BGE-small improved over hashed TF-IDF (0.8658 vs. 0.8197) and negation-scope features lifted the baseline from 0.8689 to 0.8785, paired with SHAP error attribution.
  * Engineered a one-click `run_all.py` reproducible workflow and a 4-view linked Streamlit dashboard.
  * [Details](/portfolio/amazon-games-mining/) · [Code](https://github.com/blossom-rt/amazon-games-mining)

* **Oct. – Nov. 2026: Error Structure and Representation Redundancy in Isolated-Letter Speech Recognition (UCI ISOLET)** *(Independent)*
  * Built a representation × classifier benchmark matrix and 9-member heterogeneous ensemble on the speaker-disjoint ISOLET split (617 features, 26 classes, 6,238 train / 1,559 test), showing accuracy plateaus near 96% and ruling out feature/model capacity bottlenecks.
  * Normalized RBF kernel bandwidth via median squared training distances and applied 5-fold CV with McNemar's test, proving PCA-170 + RBF-SVM's apparent gain came from `gamma='scale'` dimension drift.
  * Traced ~80% of errors to same-vowel group confusion (16.0× higher than cross-group); merging into 8 vowel groups raised RBF-SVM accuracy from 96.02% to 99.42%.
  * [Details](/portfolio/pattern-recognition-isolet/) · [Code](https://github.com/blossom-rt/pattern-recognition-isolet)

* **Summer 2026: ZhiJing — Knowledge-Graph Intelligent Tutoring System** *(Team Lead)*
  * Full-stack teaching platform developed by our project team (team lead), built with Spring Boot 3.5, MyBatis-Plus, MySQL 8.0 (22 tables), JWT, Vue 3 + Vite + Element Plus, Three.js 3D knowledge graphs, ECharts/D3, DeepSeek API, and Docker Compose across student, instructor, and admin portals.
  * [Details](/portfolio/kg-intelligent-tutoring-system/) · [Code](https://github.com/blossom-rt/kg-intelligent-tutoring-system)

* **Spring 2026: Oil & Gas Pipeline Corrosion Defect Detection**
  * Benchmarked 5 classical ML classifiers (SVM, Gradient Boosting, Random Forest, KNN, Decision Tree) against Deep MLP and TabNet on 10,292 synthetic/augmented oil-well records (8 features, leakage-free train-only scaling), with RBF-SVM achieving 97.47% accuracy and Deep MLP achieving 96.18% (0.9885 ROC-AUC).
  * [Details](/portfolio/oil-gas-pipeline-corrosion-detection-ml/) · [Code](https://github.com/blossom-rt/oil-gas-pipeline-corrosion-detection-ml)

* **Additional Coursework Projects**
  * Book Management System (Spring Boot 3 + MyBatis-Plus + MySQL + Vue 3), Machine Learning Course Experiments (classical ML baseline shared with pipeline project + 99.41% blind-test MNIST PyTorch CNN + Flask demo), Oilfield Workover Cost System (SQL Server + .NET 10 Web API + Vue 3 + ECharts), and Data Structures & Algorithms Practice (29 standalone C programs across 8 modules: IDA\*, Bidirectional A\*, Q-Learning, Simulated Annealing, and Dijkstra). See [Projects](/portfolio/).

Honors & Awards
======
* **[National Scholarship](http://www.moe.gov.cn/srcsite/A05/s7505/202512/t20251225_1424488.html)**, Ministry of Education of China *(2024–2025)*
* **First-Class University Scholarship**, China University of Petroleum-Beijing at Karamay *(2025–2026)*

Skills
======
* **Programming Languages**: Python, C/C++, Java, SQL (MySQL, SQL Server), JavaScript
* **Machine Learning & Data Science**: PyTorch, scikit-learn, NumPy, pandas, Matplotlib, Seaborn, SHAP, Streamlit, HiGHS
* **Development Frameworks**: Spring Boot 3, MyBatis-Plus, Vue 3, Vite, Element Plus, Three.js, Flask, .NET
* **Tools & Environment**: Git, Docker, Linux (Ubuntu), Conda, LaTeX, VS Code, Zed
* **Methods**: Linear Programming & Convex Optimization, Model Predictive Control (MPC), Causal Inference & Statistical Reasoning, Error Attribution, Reproducible Workflows

Activities
======
* **Vice President**, CUPK Aerospace & Astronomy Association *(Sept. 2026 – Present)*
