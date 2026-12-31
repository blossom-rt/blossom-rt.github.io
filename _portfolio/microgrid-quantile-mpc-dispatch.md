---
title: "Quantile Safety-Margin Planning & Shrinking-Horizon Quantile-MPC for Grid-Connected Microgrids"
excerpt: "Multi-stage causal optimization and shrinking-horizon Quantile-MPC for high-PV microgrid dispatch under uncertainty — pure LP via KKT proof, ¥1.024M cost reduction, ~126× faster than full LDR."
collection: portfolio
order: 1
category: research
period: "Dec. 2026 · Independent"
tags:
  - Quantile-MPC
  - Linear Programming
  - HiGHS
  - Python
teaser: "/images/projects/microgrid/architecture.png"
teaser_alt: "Two-layer microgrid physical energy flow and strictly causal Quantile-MPC decision architecture"
repo: "https://github.com/blossom-rt/microgrid-quantile-mpc-dispatch"
highlight: "−7.03% cost (¥1.024M) · 11.9 ms LP · ~126× vs. LDR"
---

An independent optimization modeling and control study targeting high-PV grid-connected microgrids operating at 10-minute resolution (144 steps/day) with bidirectional lossy energy storage (12,000 kWh capacity, `[1,200, 10,800]` kWh SOC bounds, 5,000 kW power limit, 90% charge/discharge efficiency) and asymmetric imbalance penalties (`0.5×` downward curtailment penalty, `1.5×` intraday upward purchase, `5.0×` real-time emergency backup).

## Key Contributions

- **Strictly Causal Forecasting & Dynamic Quantile-MPC**: Combined strictly causal forecasting (0.0 kWh counterfactual future-perturbation leakage across all routes), newsvendor critical-quantile safety margins, and heteroscedastic dynamic quantile shrinking-horizon Model Predictive Control (Quantile-MPC) across deterministic, day-ahead stochastic, 4-epoch rolling, and volatile real-time pricing regimes.
- **Exact LP Relaxation via KKT Proof**: Proved through KKT stationarity and complementary slackness conditions that simultaneous charging and discharging are automatically excluded whenever round-trip efficiency is strictly below 1 (`0.81 < 1`) and electricity prices are positive — eliminating binary variables and keeping a pure continuous sparse LP solved by HiGHS in **11.9 ms** (day-ahead) and **113.5 ms** (rolling) per day.
- **334-Day Evaluation & LDR Benchmark**: Across the 334-day evaluation horizon, 4-epoch rolling Quantile-MPC reduced total electricity cost by **¥1.024M (−7.03%)** under fixed TOU tariffs (and **¥933.5K / −6.13%** under volatile pricing) while cutting 5× emergency energy purchases by **64.06%**. On the January walk-forward benchmark against full Linear Decision Rules (LDR), Quantile-MPC achieved lower Oracle regret (**5.84% vs. 11.29%**), 100.00% open-loop SOC compliance (vs. 92.53%), and **~126× faster** solve times (36.8 ms vs. 4,634.1 ms/day).
- **Game-Theoretic Attribution & Zero-Error Audit**: Quantified the exact Shapley value of each forecast update epoch across all 8 coalitions (18:00 accounts for **91.90%** of total rolling savings, with **+¥1.002M** coalition synergy) and verified all five submission workbooks through an independent **47,096-item** physical conservation, SOC, and billing audit (**0 errors, 0 warnings**).

## Visual Highlights

<figure class="project-figure">
  <img src="/images/projects/microgrid/architecture.png" alt="Microgrid physical energy flow and strictly causal Quantile-MPC system architecture" loading="lazy">
  <figcaption>Two-layer system architecture: physical 10-minute energy balance and storage constraints (top) coupled with strictly causal forecasting, heteroscedastic quantile safety margins, shrinking-horizon LP/MPC, and closed-loop settlement (bottom).</figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/microgrid/cumulative-cost.png" alt="334-day cumulative electricity cost and 5x emergency purchase trajectories across four dispatch strategies" loading="lazy">
  <figcaption>334-day cumulative electricity cost (a) and 5× emergency power purchase trajectories (b) across P2, P3, P4-2, and P4-3, showing ¥1.024M (−7.03%) cost savings and 64.1% emergency energy reduction under fixed-TOU rolling Quantile-MPC (P3 vs. P2).</figcaption>
</figure>

<figure class="project-figure">
  <img src="/images/projects/microgrid/shapley-ldr.png" alt="Exact Shapley value attribution across forecast coalitions and January LDR benchmark" loading="lazy">
  <figcaption>Exact Shapley value attribution across all eight forecast-epoch coalitions over 334 days (a1–a2; 18:00 contributes +¥767K / 91.9%, coalition synergy +¥1.002M) and January benchmark against Linear Decision Rules showing daily cumulative cost overrun (b1) and 10-minute realized SOC bound adherence (b2).</figcaption>
</figure>

## Repository

Source code, single-source-of-truth metric scripts, and full reproducibility runner: [blossom-rt/microgrid-quantile-mpc-dispatch](https://github.com/blossom-rt/microgrid-quantile-mpc-dispatch).
