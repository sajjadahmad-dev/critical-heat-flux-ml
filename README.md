# Critical Heat Flux (CHF) Prediction using Machine Learning

A small research project exploring **Critical Heat Flux (CHF) prediction** using real experimental data from the public **NRC/Groeneveld CHF database**.

The goal of this project was not only to build accurate machine learning models, but also to understand **why** the models make their predictions using explainable AI techniques.

---

## Project Overview

This project is divided into two notebooks.

### 1. Data Validation and Preprocessing

In the first notebook I focused on understanding the dataset before applying any machine learning.

Tasks performed:

- Loaded the NRC/Groeneveld CHF dataset
- Checked dataset dimensions
- Verified missing values
- Checked duplicate records
- Verified data types
- Validated physical values
- Standardized feature names
- Verified measurement units
- Visualized data distributions
- Generated correlation analysis

> No experimental samples or outliers were removed because they represent real measured data.

---

### 2. Machine Learning and Explainable AI

The second notebook contains the complete machine learning pipeline.

Implemented:

- Physics baseline using the **Biasi correlation**
- Random Forest regression
- Feedforward Neural Network (PyTorch)
- Bootstrap uncertainty estimation
- SHAP explainability
- Partial Dependence Plots (PDP)

---

# Dataset

- Source: NRC / Groeneveld Critical Heat Flux Database
- Experimental samples: **24,579**
- Real experimental measurements
- Multiple experimental facilities and publications

Input features:

| Feature | Unit |
|----------|------|
| Diameter | mm |
| Heated Length | m |
| Pressure | MPa |
| Mass Flux | kg/m²/s |
| Critical Quality | - |
| Inlet Enthalpy Deficit | kJ/kg |
| Inlet Temperature | °C |

Target:

- Critical Heat Flux (CHF)

---

# Results

| Model | RMSE | MAE | R² |
|------|------:|------:|------:|
| Biasi Correlation | 1150.24 | 713.60 | 0.478 |
| Random Forest | **146.96** | **71.83** | **0.991** |
| Neural Network | 630.72 | 444.74 | 0.835 |

The Random Forest achieved the best overall performance on the processed dataset.

---

# Project Workflow

```
NRC Dataset
      │
      ▼
Data Validation
      │
      ▼
Preprocessing
      │
      ▼
Feature Engineering
      │
      ▼
Physics Baseline (Biasi)
      │
      ▼
Random Forest
      │
      ▼
Neural Network
      │
      ▼
Bootstrap Uncertainty
      │
      ▼
SHAP Explainability
      │
      ▼
Partial Dependence Analysis
```

---

# Visualizations

## Correlation Matrix

![](fig1_correlation.png)

---

## Model Comparison

![](fig2_model_comparison.png)

---

## Bootstrap Uncertainty Estimation

![](fig3_bootstrap.png)

---

## SHAP Summary Plot

![](fig4_shap_summary.png)

---

## Partial Dependence Plots

![](fig5_pdp.png)

---

# Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- PyTorch
- SHAP

---

# Future Improvements

- Group-aware train/test splitting
- K-Fold Cross Validation
- Hyperparameter Optimization
- XGBoost comparison
- Groeneveld Lookup Table comparison
- Transformer-based regression models

---