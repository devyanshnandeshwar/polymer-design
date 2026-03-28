# Polymer Gas Separation Predictor

## Business Overview

### What it is
This project is an advanced Data Science and Machine Learning pipeline that predicts the gas filtration capabilities of various polymer materials. By translating complex chemical structures (SMILES) into machine-readable data, it uses Gaussian Process Regression to forecast how efficiently these materials can separate gases like CO2, CH4, and N2.

### What problem it solves
In the clean tech and industrial sectors, developing new materials for carbon capture and gas separation is traditionally a slow, expensive, and trial-and-error-driven laboratory process. This digital tool screens thousands of potential polymer structures instantly. It identifies high-performance candidates that break the traditional efficiency-selectivity trade-off (the Robeson Upper Bound), drastically reducing R&D costs, saving time-to-market, and accelerating green innovation before any physical synthesis is required.

### Project Contribution
Developed during a 6-week business-focused internship, this repository bridges the gap between raw technical models and strategic business application. The contribution involves transforming exploratory data science code into a structured, understandable, and commercially viable project repository. By streamlining the code, defining its value proposition, and packaging it for stakeholder review, this asset is positioned as a strategic tool for driving sustainable technology R&D.

## Technical Details
- **Language**: Python (Jupyter Notebook)
- **Core Libraries**: `rdkit`, `scikit-learn`, `pandas`, `numpy`, `matplotlib`
- **Model**: Gaussian Process Regressor (GPR) with RBF and Matern Kernels
- **Features**: 2048-bit RDKit topological fingerprints (5-mers)

## Repository Structure
- `DIA_Quantum.ipynb`: The core analytical notebook containing data loading, fingerprint generation, model training, and performance visualization.
- `requirements.txt`: Necessary Python dependencies to reproduce the environment.
- `README.md`: Project documentation and business context.
