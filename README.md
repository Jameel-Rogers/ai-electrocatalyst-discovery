# AI Electrocatalyst Discovery

A machine learning pipeline for predicting adsorption energies of reaction intermediates on electrocatalyst surfaces — progressing from classical ML baselines through to a message-passing GNN with uncertainty quantification and an active learning loop.

## Project Goal

Accelerate electrocatalyst screening for green hydrogen (HER), oxygen evolution (OER), and CO₂ reduction (CO2RR) by learning structure-property relationships directly from DFT-calculated datasets.

## Model Progression

| Phase | Model | Dataset | Target |
|-------|-------|---------|--------|
| 1 | Random Forest + XGBoost | Materials Project | Formation energy (eV/atom) |
| 2 | CGCNN | Materials Project + OC20 | Formation energy / Adsorption energy |
| 3 | SchNet-style GNN | OC20 IS2RE | Adsorption energy (eV) |
| 4 | Directional GNN + UQ | OC22 oxides | Adsorption energy + uncertainty |
| 5 | Active Learning loop | OC22 oxides | Efficient DFT candidate selection |

## Datasets

- [Open Catalyst Project (OC20/OC22)](https://github.com/Open-Catalyst-Project/ocp)
- [Materials Project](https://materialsproject.org)

## Stack

Python 3.10 · PyTorch 2.x · PyTorch Geometric · matminer · pymatgen · scikit-learn · XGBoost · wandb

## Repository Structure
```
data/         Raw and processed datasets
notebooks/    Jupyter notebooks (one per phase)
models/       Saved model checkpoints
scripts/      Training and evaluation scripts
results/      Metrics, plots, and result tables
docs/         Notes and literature summaries
```

## Status

🔧 Phase 0 — Environment setup and scaffolding (in progress)

## Results

*To be updated as each phase completes.*
