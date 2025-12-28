# BAXDT: Blockchain-Assisted Explainable Decision Traces

This repository contains the official prototype implementation and experimental code for the paper:

**"Blockchain-assisted explainable decision traces (BAXDT): An approach for transparency and accountability in artificial intelligence systems"**
*Published in: Knowledge-Based Systems (2025)*

## Overview
BAXDT is a novel architecture designed to enhance the transparency and auditability of AI systems. It creates comprehensive, immutable records for AI decisions by integrating:
- **SHAP-based Explanations** with "Actual Value" tracking.
- **Explanation Density Metric ($EDM_{SHAP}$):** A novel metric to quantify explanation conciseness (verified via Kneedle algorithm).
- **Blockchain Integration:** Ensuring tamper-proof storage of decision traces.

## Contents
- `BAXDT_prototype.ipynb`: The main notebook containing the full pipeline:
  1. Model Training (Random Forest on Breast Cancer Wisconsin dataset)
  2. Kneedle-based Threshold Verification (Empirical support for 80% threshold)
  3. Generation of the Unified Decision Trace (JSON)
  4. Blockchain Simulation & Immutability Checks
  5. Scalability Experiments

## Installation & Requirements
The code is implemented in Python. Key dependencies include:

```bash
pip install shap kneed pandas numpy scikit-learn
# Optional for live blockchain test:
# pip install web3


CITATION
If you use this code or architecture in your research, please cite our paper:

@article{parlak2025baxdt,
  title={Blockchain-assisted explainable decision traces (BAXDT): An approach for transparency and accountability in artificial intelligence systems},
  author={Parlak, İsmail Enes},
  journal={Knowledge-Based Systems},
  volume={329},
  pages={114402},
  year={2025},
  publisher={Elsevier}
}
