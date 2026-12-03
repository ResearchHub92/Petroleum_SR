# Structural Resilience and Hierarchical Reinforcement Learning in Petroleum Trade Networks

[![Status: Research Proposal & Methodology Framework](https://img.shields.io/badge/status-research%20framework-blue.svg)]()
[![Methodology: 21 Phases](https://img.shields.io/badge/phases-21-success.svg)]()

This repository outlines the complete methodological framework, architectural design, and evaluation pipelines for modeling, simulating, and stabilizing global petroleum trade networks under systemic shocks and geopolitical disruptions. 

---

## 📌 Project Overview

Global petroleum supply chains face severe structural vulnerabilities caused by geopolitical tensions, trade restrictions, and sudden production shocks. Traditional static trade models fail to capture dynamic topological shifts in international energy flows. 

To overcome this limitation, this research establishes a rigorous **21-phase methodological framework** integrating:
1. **Time-Varying Multiplex Networks:** Modeling energy trade dependencies, production sites, refineries, and transport nodes.
2. **Structural Resilience Enhancement (SR-E):** Quantifying system robustness and validating metrics against targeted attacks.
3. **Graph Representation Learning (GRL):** Leveraging Temporal Graph Networks (TGN) and Graph Neural Networks (GNN) for structural feature extraction.
4. **Hierarchical Reinforcement Learning (HRL):** Combining macro-level strategic planning (SAC) with micro-level multi-agent reactive policies (MAPPO) to dynamically manage supply flows and ensure energy security.

---

## 📂 Data Sources

The framework relies on internationally recognized energy and trade databases:
- **IEA (International Energy Agency):** Oil Information & Gas Trade Flows ([IEA Data Sets](https://www.iea.org/data-and-statistics/data-sets))
- **EIA (U.S. Energy Information Administration):** Open Data API for Petroleum ([EIA Open Data](https://www.eia.org/opendata))
- **JODI (Joint Organizations Data Initiative):** Oil World Database ([JODI Data Downloads](https://www.jodidata.org/oil/database/data-downloads.aspx))

**Core Variables Tracked:**
- Production (Crude Oil, Refinery Output, Refining Capacity)
- Demand (Industrial & Consumer Petroleum Demand)
- Trade (Bilateral Trade Flow Matrix, Imports, Exports)
- Storage & Reserves (Crude Oil Stocks, Proven Reserves)
- Pricing Indicators

---

## 🏗️ Network Topology (Nodes & Edges)

The energy infrastructure is modeled as a multiplex network:
- **Nodes:** Oil Fields / Wellheads, Refineries, Storage Systems, Transmission Pipeline Nodes, Ports / Terminals, and Consumer Hubs.
- **Edges:** Oil Flow paths, Trade Dependencies, and Backup/Storage Dependencies.

---

## ⚙️ Methodological Framework (21 Phases)

The research workflow spans 21 structural phases:
- **Phase 1–3:** Data Collection, Data Engineering (ADF/KPSS stationarity tests, outlier correction), and Exploratory Data Analysis (EDA).
- **Phase 4–6:** Temporal Network Construction, Network Analysis (8 centrality metrics, 4 structural measures, 5 resilience indicators), and SR-E Design.
- **Phase 7–10:** Graph Representation Learning (TGN/GNN), RL Environment Formulation, Stage I Structural Reinforcement (SAC vs. baselines: PPO, TD3, DDPG, etc.), and Shock Simulation Engine Design.
- **Phase 11–15:** Stage II Reactive Policy Layer (MAPPO multi-agent coordination), Hierarchical vs. Flat Policy Comparison, RL Evaluation, Network Evaluation, and Energy Infrastructure Resilience Index (EIRI) computation.
- **Phase 16–21:** Parameter Sensitivity Analysis, Advanced Robustness Evaluation (Random/Targeted/Cascading failures, Compound crises), Component-Level Ablation Studies (10 configurations), Rigorous Statistical Validation (Shapiro-Wilk, ANOVA, Kruskal-Wallis, Friedman, Effect Sizes), Model Explainability (SHAP, Attention), and Causal Validation (Granger, PCMCI, SCM).

---

## 📊 Evaluation & Validation Metrics

- **Reinforcement Learning Metrics:** Mean/Median Reward, Reward Variance, Convergence Speed, Sample Efficiency, and Training Stability.
- **Network & Resilience Metrics:** Reliability, Availability, Supply Security, and EIRI (combining Reliability, Robustness, Redundancy, and Adaptability).
- **Statistical Rigor:** Empirical validation across multiple independent episodes utilizing non-parametric tests and effect size measurements (Cohen's d, Cliff's Delta, Hedge's g).

---

## 📜 Citation

If you utilize this framework or methodology in your academic work, please reference:
```bibtex
@article{petroleum_trade_resilience_2026,
  title={Structural Resilience in Global Petroleum Trade Networks: A Hierarchical Reinforcement Learning and Graph-Aware Approach},
  author={omid sarhadbani}
  email=omid.sarhadbani@gmail.com,
  year={2026}
}

