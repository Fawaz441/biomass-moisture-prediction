# 🌿 Biomass Moisture Prediction using NIR Spectra

## 📌 Overview
This project focuses on predicting the **moisture content of biomass** using **near-infrared (NIR) spectral data**.

The idea is to use spectral measurements from biomass samples (like wood chips, bark, and sawdust) and apply machine learning models to estimate their moisture content. This is useful because traditional lab measurements are slow, while NIR allows for fast, non-destructive analysis.

---

## 📊 Dataset

The dataset consists of **NIR spectra collected from solid biomass samples**.

### 🌲 Samples
- Mixtures of:
  - Pine and spruce wood chips  
  - Bark  
  - Forest residues  
  - Sawdust  

- Total samples: **125**  
- Each sample has **5–7 replicate scans**

---

### 🔬 Spectral Data

- Spectral range: **834–2500 nm** (12000–4000 cm⁻¹)  
- Data points per spectrum: **1037**  
- Resolution: **16 cm⁻¹**  
- Measurement type: **Diffuse reflectance (relative absorbance)**  

Samples were measured while moving on a turntable, which introduces noise and scattering effects.

---

## 🎯 Target

The goal is to predict **biomass moisture content**, measured using standardized laboratory methods.

This is a **regression problem**, where models learn the relationship between spectral features and moisture levels.

---

## ⚠️ Data Characteristics & Challenges

- **High-dimensional data** (1000+ wavelengths per sample)  
- Strong **collinearity** between spectral variables  
- **Noise and scattering effects** due to particle size and movement  
- Multiple scans per sample → requires careful validation (grouping)  

---

## ⚙️ Preprocessing (Chemometrics)

To clean and stabilize the spectra, several preprocessing techniques are applied:

- **SNV (Standard Normal Variate)**  
  Removes baseline shifts and normalizes intensity  

- **MSC (Multiplicative Scatter Correction)**  
  Corrects scattering effects (offset + slope)  

- **Savitzky–Golay (SG) filtering**  
  Smooths noise and optionally computes derivatives  

- **Baseline correction / detrending**  
  Removes low-frequency distortions  

- **Spectral region selection**  
  Focus on moisture-relevant regions (O–H bands)  

---

## 🧠 Modeling Approaches

### 1. PLSR (Baseline)
- Main chemometric model  
- Handles high-dimensional, correlated data well  
- Uses latent variables  

### 2. Support Vector Regression (SVR)
- Captures non-linear relationships  

### 3. Artificial Neural Networks (ANN)
- Learns complex patterns from spectral data  

---

## 📈 Evaluation

Models are evaluated using:

- **R² (coefficient of determination)**  
- **RMSE (Root Mean Squared Error)**  
- **RMSECV (cross-validated RMSE)**  
- **RPD (Residual Predictive Deviation)**  

### Validation strategy:
- Grouped cross-validation (no leakage between replicates)  
- Optional external test set for final evaluation  

---

## 🚀 Goal of the Project

- Compare different preprocessing techniques  
- Evaluate multiple ML models  
- Understand how preprocessing impacts prediction accuracy  
- Identify the best pipeline for biomass moisture prediction  

---

## 🧾 Notes

- Preprocessing plays a **huge role** in performance  
- Grouped validation is critical due to replicate scans  
- PLSR is a strong baseline for spectral data  
- Results depend heavily on wavelength selection and noise handling  
