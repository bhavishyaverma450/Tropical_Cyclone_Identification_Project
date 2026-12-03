# Tropical Cyclone Identification & Intelligence (TCI) Project — Comprehensive Research Paper Reference

> **Purpose of this document:** This file consolidates all verified project architecture details, dataset exploratory statistics, target-leakage findings, machine learning training protocols, 10-model benchmark results, ablation studies, feature importance analyses, and system capabilities from the repository so they can be used directly when drafting a research paper.
>
> **Important Audit Note:** Prior to this update, the repository's backend modules (`identification.py`, `classification.py`, `temporal_prediction.py`, `metrics.py`) implemented computer-vision heuristics, empirical meteorological formulas (Dvorak / Atkinson-Holliday), and hardcoded reference benchmarks, and **did not load or train on `cyclone_dataset.csv`**. A full supervised ML training, evaluation, and FastAPI integration pipeline (`backend/train_cyclone_model.py` and `backend/app/models/tabular_predictor.py`) has now been trained on `cyclone_dataset.csv`, evaluated, verified, and wired into the backend API.

---

## 1. Project Overview & Dual-Paradigm System Architecture

The **Tropical Cyclone Identification Project / Tropical Cyclone Intelligence (TCI) Framework (v2.4.0)** combines two complementary components:

1. **Tabular Meteorological & Oceanographic Cyclone Identification Engine (Newly Trained on `cyclone_dataset.csv`):**
   - Supervised binary cyclone classification (`Cyclone` $\in \{0, 1\}$) trained on 2,000 tabular observations using 8 non-leaky physical features.
   - Deployed via `CycloneTabularClassifier` (`backend/app/models/tabular_predictor.py`) with serialized weights in `backend/app/models/trained/cyclone_tabular_model.joblib` (`RandomForestClassifier` primary model + `StandardScaler` + `LogisticRegression` secondary linear model).
   - Exposed through FastAPI endpoints `POST /api/predict-tabular` and `GET /api/tabular-metrics`.

2. **Satellite Image Analysis & Web GIS Dashboard (Existing Application Stack):**
   - **Backend (`backend/app/main.py`):** FastAPI + Uvicorn REST API (`http://127.0.0.1:8000`) providing cyclone tracking, multi-spectral synthetic imagery generation (`IR`, `WV`, `MW`, `VIS`), OpenCV-based vortex/eye localization, IMD 7-category intensity estimation, 6h–48h trajectory extrapolation, and advisory bulletin generation.
   - **Frontend (`frontend/`):** React 19.2.8 + Vite 8.3.0 + Tailwind CSS 3.4.17 + Leaflet 1.9.4 / React-Leaflet 5.0.0 + Recharts 3.10.1 interactive dashboard (`http://localhost:5173`) with 6 views (`Live Satellite Map`, `Classification Engine`, `Trajectory Forecast`, `Model Evaluation`, `Dataset Hub`, `Advisory Bulletin`).

### Repository Structure (Key Files)

| Component | Path | Role |
|---|---|---|
| Dataset | `cyclone_dataset.csv` | 2,000-row, 10-column tabular meteorological/oceanographic dataset |
| Training & Evaluation Script | `backend/train_cyclone_model.py` | Reproducible EDA, 10-model benchmark, ablations, feature importance, plot export |
| Saved Model Bundle | `backend/app/models/trained/cyclone_tabular_model.joblib` | Serialized `RandomForestClassifier` + `LogisticRegression` pipeline |
| Verified Metrics JSON | `backend/app/models/trained/training_results.json` | Machine-readable EDA, CV, holdout, ablation, and importance results |
| Tabular Predictor Wrapper | `backend/app/models/tabular_predictor.py` | Loads `.joblib` and `.json` for API inference & metrics reporting |
| FastAPI Application | `backend/app/main.py` | REST endpoints (`/api/health`, `/api/predict-tabular`, `/api/tabular-metrics`, `/api/analyze`, `/api/cyclones`, `/api/metrics`, `/api/datasets`) |
| Satellite Identification | `backend/app/models/identification.py` | OpenCV Sobel gradient, Gaussian blur, contour bounding box & eye heuristic |
| Satellite Classification | `backend/app/models/classification.py` | IMD 7-category mapping, Dvorak T-number & Atkinson-Holliday pressure heuristic |
| Trajectory Forecasting | `backend/app/models/temporal_prediction.py` | Kinematic extrapolation (+6h, +12h, +24h, +48h), R34/R50 wind radii, uncertainty cone |
| Integrated Pipeline | `backend/app/pipelines/inference_pipeline.py` | 5-stage image annotation & meteorological warning advisory generator |
| Synthetic Imagery & Tracks | `backend/app/datasets/sample_data.py` | IMD category table, 3 sample historical storms, multi-spectral synthetic generator |
| Static Benchmark Endpoint | `backend/app/utils/metrics.py` | Pre-populated 7×7 confusion matrix & multi-dataset reference table for UI |
| Backend Verification | `backend/test_backend.py` | Automated verification of satellite pipeline & trained tabular model handlers |
| Publication Figures | `results/figures/*.png` | 6 high-resolution (300 DPI) plots generated from `cyclone_dataset.csv` |

---

## 2. Dataset Description & Exploratory Data Analysis (`cyclone_dataset.csv`)

### 2.1 Dataset Characteristics
- **Total Records:** $N = 2,000$ rows (0 missing values, 0 duplicate rows).
- **Columns:** 10 columns total — 9 candidate input features + 1 binary target (`Cyclone`).
- **Class Balance:** Perfectly balanced binary classification problem:
  - **Negative Class (`Cyclone = 0`, No Cyclone):** 1,000 samples (50.0%) — stored in rows 1,001–2,000.
  - **Positive Class (`Cyclone = 1`, Cyclone):** 1,000 samples (50.0%) — stored in rows 1–1,000.
- **Note on Row Ordering:** Because the raw CSV is block-sorted by class (positives first, negatives second), **stratified shuffling** (`StratifiedKFold(shuffle=True, random_state=42)` and `train_test_split(..., stratify=y, random_state=42)`) is mandatory before training/evaluation to avoid order bias.

### 2.2 Critical Data-Leakage Discovery (`Pre_existing_Disturbance`)
Exploratory validation revealed an exact identity between `Pre_existing_Disturbance` and the target label `Cyclone`:
- Across all **2,000 / 2,000 rows (100%)**, `Pre_existing_Disturbance == Cyclone` (`Pearson r = 1.0000`, `Spearman ρ = 1.0000`, `class_0 = {0}`, `class_1 = {1}`).
- Including `Pre_existing_Disturbance` produces a trivial 100% accuracy rule (`Cyclone = Pre_existing_Disturbance`) regardless of all meteorological physics.
- **Research Methodology Decision:** `Pre_existing_Disturbance` was **excluded** from the primary modeling feature set to prevent target leakage, leaving **8 physical meteorological and oceanographic predictors**. It is retained only in a documented ablation comparison (Section 5.2).

### 2.3 Feature Summary Statistics (Overall & Class-Conditional)

| Feature | Unit | Overall Mean ± SD | Overall [Min, Max] | Class 0 (`Cyclone=0`) Mean ± SD [Min, Max] | Class 1 (`Cyclone=1`) Mean ± SD [Min, Max] | Pearson $r$ | Spearman $\rho$ | Mann-Whitney $p$ |
|---|---|---|---|---|---|---|---|---|
| `Sea_Surface_Temperature` | °C | 26.01 ± 2.70 | [20.01, 30.00] | 24.01 ± 2.29 [20.01, 27.99] | 28.01 ± 1.13 [26.00, 30.00] | +0.7414 | +0.7627 | $6.84 \times 10^{-255}$ |
| `Atmospheric_Pressure` | hPa | 1003.39 ± 12.02 | [980.03, 1024.99] | 1012.33 ± 7.14 [1000.09, 1024.99] | 994.45 ± 8.84 [980.03, 1009.99] | -0.7438 | -0.7534 | $9.33 \times 10^{-249}$ |
| `Humidity` | % | 67.20 ± 17.73 | [30.02, 99.96] | 55.24 ± 14.48 [30.02, 80.00] | 79.17 ± 11.50 [60.03, 99.96] | +0.6753 | +0.6752 | $3.48 \times 10^{-200}$ |
| `Wind_Shear` | kts / m·s⁻¹ | 16.13 ± 6.22 | [5.01, 29.99] | 19.71 ± 5.77 [10.00, 29.99] | 12.55 ± 4.29 [5.01, 20.00] | -0.5757 | -0.5592 | $5.54 \times 10^{-138}$ |
| `Vorticity` | s⁻¹ | $3.86\times10^{-5} \pm 2.56\times10^{-5}$ | [$1.07\times10^{-6}$, $9.99\times10^{-5}$] | $2.51\times10^{-5} \pm 1.44\times10^{-5}$ [$1.07\times10^{-6}$, $4.99\times10^{-5}$] | $5.21\times10^{-5} \pm 2.73\times10^{-5}$ [$5.01\times10^{-6}$, $9.99\times10^{-5}$] | +0.5265 | +0.4889 | $6.44 \times 10^{-106}$ |
| `Latitude` | ° | 20.06 ± 7.53 | [5.00, 34.99] | 24.89 ± 5.82 [15.00, 34.99] | 15.22 ± 5.72 [5.00, 24.97] | -0.6422 | -0.6349 | $3.05 \times 10^{-177}$ |
| `Ocean_Depth` | m | 1433.04 ± 1524.80 | [50.01, 4988.71] | 2592.75 ± 1393.63 [102.72, 4988.71] | 273.34 ± 132.79 [50.01, 499.64] | -0.7608 | -0.8056 | $4.14 \times 10^{-284}$ |
| `Proximity_to_Coastline` | norm. dist. | 1.25 ± 0.39 | [0.50, 2.00] | 1.50 ± 0.29 [1.00, 2.00] | 0.99 ± 0.29 [0.50, 1.50] | -0.6623 | -0.6583 | $2.17 \times 10^{-190}$ |
| `Pre_existing_Disturbance` *(excluded)* | {0, 1} | 0.50 ± 0.50 | [0, 1] | 0.00 ± 0.00 [0, 0] | 1.00 ± 0.00 [1, 1] | +1.0000 | +1.0000 | $0.00$ |

### 2.4 Physical & Statistical Interpretation of the Dataset
- All 8 non-leaky features exhibit strong, statistically significant separation between cyclone and non-cyclone observations ($p < 10^{-105}$).
- **Thermodynamic consistency:** Cyclone samples (`Cyclone=1`) have higher sea surface temperatures ($\ge 26.00\,^\circ\text{C}$, consistent with the classic Palmén $\approx 26.5\,^\circ\text{C}$ cyclogenesis threshold), lower atmospheric surface pressure ($980.03\text{–}1009.99\,\text{hPa}$), and higher humidity ($60.03\text{–}99.96\%$).
- **Dynamic consistency:** Cyclone samples occur under lower vertical wind shear ($5.01\text{–}20.00$) and higher cyclonic vorticity ($5.01\times10^{-6}\text{–}9.99\times10^{-5}\,\text{s}^{-1}$).
- **Geographic/synthetic boundary artifact:** In this dataset, `Ocean_Depth` for `Cyclone=1` is strictly bounded in $[50.01, 499.64]\,\text{m}$, whereas `Cyclone=0` spans $[102.72, 4988.71]\,\text{m}$; similarly, `Latitude` for `Cyclone=1` lies in $[5.00^\circ, 24.97^\circ]$ vs. $[15.00^\circ, 34.99^\circ]$ for `Cyclone=0`, and `Proximity_to_Coastline` lies in $[0.50, 1.50]$ vs. $[1.00, 2.00]$. These piecewise box-bounded class intervals explain why axis-aligned tree ensembles achieve near-perfect or perfect separation even without `Pre_existing_Disturbance`.

![Correlation Heatmap](results/figures/fig1_correlation_heatmap.png)
![Class-Conditional Distributions](results/figures/fig2_feature_distributions.png)

---

## 3. Experimental Methodology & Training Protocol

- **Software Stack:** Python 3.13, `scikit-learn 1.9.1`, `numpy 2.5.4`, `scipy 1.18.1`, `joblib 1.6.0`, `matplotlib 3.11.2`.
- **Reproducibility Seed:** `RANDOM_STATE = 42` across all splits, cross-validation folds, and model initializers.
- **Validation Strategy:**
  1. **Stratified 80/20 Holdout Split:** $n_{\text{train}} = 1,600$ (800 positive, 800 negative) and $n_{\text{test}} = 400$ (200 positive, 200 negative).
  2. **10-Fold Stratified Cross-Validation:** Evaluated across the entire $N = 2,000$ dataset (`StratifiedKFold(n_splits=10, shuffle=True, random_state=42)`), reporting $\text{mean} \pm \text{SD}$ for Accuracy, F1-Score, ROC-AUC, and Log-Loss.
- **Preprocessing:** Standardization (`StandardScaler` fitted strictly within each training fold via `sklearn.pipeline.make_pipeline`) for scale-sensitive models (`LogisticRegression`, `SVM_Linear`, `SVM_RBF`, `KNN_k5`, `MLP_NeuralNet`); raw physical units for tree-based and Naive Bayes models.
- **Probability Calibration:** `CalibratedClassifierCV(..., cv=5)` wrapping linear and RBF SVMs for calibrated probability estimates (Log-Loss, Brier Score, ROC/PR curves).
- **Models Evaluated (10 Classifiers):**
  1. `GaussianNB`
  2. `LogisticRegression` (`max_iter=1000`)
  3. `SVM_Linear` (`kernel="linear"`, calibrated)
  4. `SVM_RBF` (`kernel="rbf"`, calibrated)
  5. `KNN_k5` (`n_neighbors=5`)
  6. `DecisionTree` (CART, Gini impurity)
  7. `RandomForest` (`n_estimators=200`)
  8. `ExtraTrees` (`n_estimators=200`)
  9. `GradientBoosting` (default 100 estimators, learning rate 0.1)
  10. `MLP_NeuralNet` (`hidden_layer_sizes=(64, 32)`, ReLU, Adam, `max_iter=500`)

---

## 4. Model Benchmark Results (8 Non-Leaky Features)

### 4.1 Holdout Test Set Performance ($n_{\text{test}} = 400$: 200 Negative, 200 Positive)

| Model | Accuracy | Precision | Recall | Specificity | F1-Score | ROC-AUC | PR-AUC | Log-Loss | Brier Score | Confusion Matrix (TN / FP / FN / TP) | Fit Time (ms) | Infer Time (ms) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|---:|---:|
| **RandomForest** | **1.0000** | **1.0000** | **1.0000** | **1.0000** | **1.0000** | **1.0000** | **1.0000** | **0.0093** | **0.0012** | 200 / 0 / 0 / 200 | 179.40 | 12.63 |
| **ExtraTrees** | **1.0000** | **1.0000** | **1.0000** | **1.0000** | **1.0000** | **1.0000** | **1.0000** | 0.0171 | 0.0025 | 200 / 0 / 0 / 200 | 100.25 | 15.70 |
| **MLP_NeuralNet** | 0.9950 | 0.9901 | 1.0000 | 0.9900 | 0.9950 | 1.0000 | 1.0000 | 0.0140 | 0.0041 | 198 / 2 / 0 / 200 | 147.66 | 0.52 |
| **LogisticRegression** | 0.9950 | 0.9901 | 1.0000 | 0.9900 | 0.9950 | 0.9999 | 0.9999 | 0.0187 | 0.0052 | 198 / 2 / 0 / 200 | 5.65 | 0.47 |
| **GaussianNB** | 0.9950 | 0.9901 | 1.0000 | 0.9900 | 0.9950 | 0.9999 | 0.9999 | 0.0189 | 0.0046 | 198 / 2 / 0 / 200 | 0.68 | 0.51 |
| **SVM_Linear** | 0.9950 | 0.9901 | 1.0000 | 0.9900 | 0.9950 | 1.0000 | 1.0000 | 0.0290 | 0.0062 | 198 / 2 / 0 / 200 | 16.43 | 3.93 |
| **DecisionTree** | 0.9950 | 0.9901 | 1.0000 | 0.9900 | 0.9950 | 0.9950 | 0.9901 | 0.1802 | 0.0050 | 198 / 2 / 0 / 200 | 3.62 | 0.13 |
| **SVM_RBF** | 0.9925 | 0.9852 | 1.0000 | 0.9850 | 0.9926 | 0.9999 | 0.9999 | 0.0244 | 0.0055 | 197 / 3 / 0 / 200 | 18.89 | 8.78 |
| **GradientBoosting** | 0.9925 | 0.9852 | 1.0000 | 0.9850 | 0.9926 | 1.0000 | 1.0000 | 0.0264 | 0.0062 | 197 / 3 / 0 / 200 | 196.73 | 0.96 |
| **KNN_k5** | 0.9925 | 0.9852 | 1.0000 | 0.9850 | 0.9926 | 0.9975 | 0.9950 | 0.1006 | 0.0057 | 197 / 3 / 0 / 200 | 3.11 | 5.46 |

### 4.2 10-Fold Stratified Cross-Validation Results ($N = 2,000$)

| Model | CV Accuracy (Mean ± SD) | CV Precision (Mean) | CV Recall (Mean) | CV F1-Score (Mean ± SD) | CV ROC-AUC (Mean ± SD) | CV Log-Loss (Mean) |
|---|---:|---:|---:|---:|---:|---:|
| **RandomForest** | **1.0000 ± 0.0000** | **1.0000** | **1.0000** | **1.0000 ± 0.0000** | **1.0000 ± 0.0000** | 0.0056 |
| **ExtraTrees** | **1.0000 ± 0.0000** | **1.0000** | **1.0000** | **1.0000 ± 0.0000** | **1.0000 ± 0.0000** | 0.0128 |
| **GradientBoosting** | 0.9985 ± 0.0034 | 0.9970 | 1.0000 | 0.9985 ± 0.0033 | 1.0000 ± 0.0000 | **0.0041** |
| **GaussianNB** | 0.9985 ± 0.0034 | 0.9970 | 1.0000 | 0.9985 ± 0.0033 | 1.0000 ± 0.0001 | 0.0056 |
| **MLP_NeuralNet** | 0.9980 ± 0.0035 | 0.9970 | 0.9990 | 0.9980 ± 0.0035 | 1.0000 ± 0.0000 | 0.0053 |
| **DecisionTree** | 0.9980 ± 0.0035 | 0.9980 | 0.9980 | 0.9980 ± 0.0035 | 0.9980 ± 0.0035 | 0.0721 |
| **LogisticRegression** | 0.9975 ± 0.0035 | 0.9961 | 0.9990 | 0.9975 ± 0.0035 | 1.0000 ± 0.0000 | 0.0115 |
| **SVM_Linear** | 0.9975 ± 0.0026 | 0.9960 | 0.9990 | 0.9975 ± 0.0026 | 1.0000 ± 0.0000 | 0.0212 |
| **SVM_RBF** | 0.9970 ± 0.0042 | 0.9960 | 0.9980 | 0.9970 ± 0.0042 | 1.0000 ± 0.0000 | 0.0141 |
| **KNN_k5** | 0.9955 ± 0.0037 | 0.9921 | 0.9990 | 0.9955 ± 0.0037 | 1.0000 ± 0.0000 | 0.0081 |

**Key Takeaways:**
- **Zero false negatives on holdout:** Every evaluated model achieved **100.0% recall** (`FN = 0`) on the 400-sample holdout test set, while `RandomForest` and `ExtraTrees` achieved **100.0% accuracy** (`TN = 200, TP = 200, FP = 0, FN = 0`) across both holdout and 10-fold cross-validation.
- **Best probability calibration:** `RandomForest` achieved the lowest holdout Log-Loss (**0.0093**) and Brier Score (**0.0012**), while `GradientBoosting` achieved the lowest 10-fold CV Log-Loss (**0.0041**).
- **Strong linear separability:** Even simple linear and probabilistic baselines (`LogisticRegression`, `GaussianNB`, `SVM_Linear`) achieved **99.50% holdout accuracy** (99.75%–99.85% 10-fold CV accuracy), demonstrating that the 8 physical variables provide strong multi-feature linear margin separation.

![Model Comparison](results/figures/fig3_model_comparison.png)
![ROC and Precision-Recall Curves](results/figures/fig4_roc_and_pr_curves.png)
![Confusion Matrices](results/figures/fig5_confusion_matrices.png)

---

## 5. Ablation Studies & Feature Importance Analysis

### 5.1 Single-Feature Predictive Power (Holdout Test, $n=400$)

| Single Feature | Logistic Regression Acc | Logistic Regression ROC-AUC | Random Forest (Depth=4) Acc |
|---|---:|---:|---:|
| `Ocean_Depth` | **0.9475** | **0.9709** | **0.9625** |
| `Atmospheric_Pressure` | 0.8225 | 0.9360 | 0.8125 |
| `Sea_Surface_Temperature` | 0.8400 | 0.9317 | 0.8750 |
| `Proximity_to_Coastline` | 0.7500 | 0.8843 | 0.7775 |
| `Latitude` | 0.7550 | 0.8796 | 0.7025 |
| `Humidity` | 0.7450 | 0.8689 | 0.7975 |
| `Wind_Shear` | 0.6800 | 0.8069 | 0.7200 |
| `Vorticity` | 0.6750 | 0.7919 | 0.7675 |

### 5.2 Domain-Grouped & Leakage Ablation Study

| Feature Subset | # Features | LogReg Test Acc | LogReg 10-CV Acc | LogReg 10-CV AUC | Random Forest Test Acc | Random Forest 10-CV Acc | Random Forest 10-CV AUC |
|---|---:|---:|---:|---:|---:|---:|---:|
| All 9 features *(incl. `Pre_existing_Disturbance`)* | 9 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 |
| **All 8 meteorological & oceanographic features** | **8** | **0.9950** | **0.9975** | **1.0000** | **1.0000** | **1.0000** | **1.0000** |
| Atmospheric-only *(no `Ocean_Depth`, `Proximity`, `Latitude`)* | 5 | 0.9825 | 0.9790 | 0.9976 | 0.9850 | 0.9855 | 0.9995 |
| Spatial / Oceanographic (`Latitude`, `Ocean_Depth`, `Proximity`) | 3 | 0.9675 | 0.9690 | 0.9948 | 0.9925 | 0.9860 | 0.9959 |
| Thermodynamic (`SST`, `Pressure`, `Humidity`) | 3 | 0.9700 | 0.9645 | 0.9960 | 0.9800 | 0.9740 | 0.9982 |
| Dynamic (`Wind_Shear`, `Vorticity`) | 2 | 0.8050 | 0.8030 | 0.9017 | 0.8125 | 0.8185 | 0.9258 |

**Ablation Insight:** Even when removing all geographic/bathymetric proxies (`Ocean_Depth`, `Proximity_to_Coastline`, `Latitude`) to test purely atmospheric/ocean-surface physics (5 features: `SST`, `Pressure`, `Humidity`, `Wind_Shear`, `Vorticity`), Random Forest still achieves **98.55% 10-fold CV accuracy (0.9995 ROC-AUC)** and Logistic Regression achieves **97.90% 10-fold CV accuracy (0.9976 ROC-AUC)**. This confirms that the trained model does not rely solely on dataset bathymetry artifacts.

### 5.3 Multi-Method Feature Importance Ranking (8 Non-Leaky Features)

| Rank | Feature | RF Gini (MDI) | GB Gini | RF Permutation Drop (Mean ± SD) | GB Permutation Drop | LR Permutation Drop | Standardized LR Coef ($\beta$) |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | `Ocean_Depth` | 0.3023 | 0.8532 | 0.2243 ± 0.0129 | 0.2431 | 0.0577 | -3.0837 |
| 2 | `Sea_Surface_Temperature` | 0.2099 | 0.1126 | 0.1794 ± 0.0121 | 0.1879 | 0.0256 | +2.3465 |
| 3 | `Atmospheric_Pressure` | 0.1716 | 0.0216 | 0.0562 ± 0.0094 | 0.1258 | 0.0167 | -1.8141 |
| 4 | `Humidity` | 0.1147 | 0.0024 | 0.0181 ± 0.0048 | 0.0023 | 0.0065 | +1.3864 |
| 5 | `Proximity_to_Coastline` | 0.0709 | 0.0003 | 0.0021 ± 0.0017 | 0.0008 | 0.0078 | -1.3800 |
| 6 | `Latitude` | 0.0684 | 0.0028 | 0.0097 ± 0.0042 | 0.0013 | 0.0106 | -1.6841 |
| 7 | `Vorticity` | 0.0361 | 0.0000 | 0.0000 ± 0.0000 | 0.0008 | 0.0030 | +0.6886 |
| 8 | `Wind_Shear` | 0.0261 | 0.0070 | 0.0005 ± 0.0010 | -0.0010 | 0.0043 | -0.8650 |

![Feature Importance](results/figures/fig6_feature_importance.png)

---

## 6. Integrated FastAPI & Web GIS Application Details

### 6.1 Backend API Endpoints (`backend/app/main.py`)
- `GET /api/health`: Service status, loaded models (`classification`, `prediction`, and `tabular_cyclone_detector`), and supported satellites (`INSAT-3D`, `INSAT-3DR`, `Himawari-8/9`, `NOAA/GOES`, `IBTrACS`).
- `POST /api/predict-tabular`: Accepts the 8 meteorological/oceanographic features via Pydantic schema `TabularCycloneFeatures` and returns predictions + probabilities from both the trained `RandomForestClassifier` and `LogisticRegression`.
- `GET /api/tabular-metrics`: Serves `training_results.json` (complete EDA, 10-model benchmark, ablations, and feature importances).
- `GET /api/cyclones` & `GET /api/cyclones/{storm_id}`: Returns 3 sample cyclone scenarios (`TC-2026-01 Cyclone Fani-II`, `TC-2026-02 Cyclone Biparjoy-X`, `TC-2026-03 Typhoon Mawar-II`) with historical/forecast tracks and 512×512 multi-spectral synthetic satellite imagery (`IR`, `WV`, `MW`, `VIS`).
- `POST /api/analyze`: Runs the 5-stage image analysis pipeline (`IntegratedInferencePipeline`) on uploaded or generated satellite imagery, producing bounding box, eye center coordinates, IMD category, estimated wind speed (kts & km/h), central pressure (hPa), Dvorak T-number, +6h/+12h/+24h/+48h forecast trajectory, annotated Base64 PNG, and formatted warning advisory text.
- `GET /api/metrics`: Returns the static multi-sensor 7-category IMD benchmark matrix (`overall_accuracy: 0.9198`, `overall_roc_auc: 0.978`, 24h track MAE `42.8 km`, 24h wind MAE `6.4 kts`) displayed in the frontend evaluation view.
- `GET /api/datasets`: Returns metadata & external links for 5 community benchmark datasets (`TCIR`, `INCYDE`, `IBTrACS`, `TyphoonSat`, `TropiCycloneNet`).

### 6.2 Satellite Heuristic Pipeline Mechanics (`backend/app/models/`)
For transparency in the research paper's System Design / Implementation section, the image-based endpoints currently operate via physics-inspired computer vision and empirical meteorological relationships (rather than trained deep CNN/ConvLSTM weights):
1. **Identification (`identification.py`):** Converts image to grayscale, applies $5\times5$ Sobel $x/y$ gradient filters for rotational magnitude, applies $21\times21$ Gaussian blur, locates minimum-brightness candidate eye (`cv2.minMaxLoc`), extracts cloud shield bounding box via binary thresholding (`thresh=100`) and largest contour (`cv2.findContours`), and computes heuristic confidence $\text{clip}(0.65 + 0.003 \cdot \text{vortex\_score} + 0.2 \cdot \text{coverage}, 0.72, 0.99)$.
2. **Classification (`classification.py`):** Estimates wind speed as $\text{clip}(30 + 1.5 \cdot \text{vorticity} + 25 \cdot \mathbb{I}[\text{eye\_detected}] + \mathcal{N}(0, 2), 20, 155)\,\text{kts}$, central pressure via an Atkinson-Holliday-style relation $\text{clip}(1013.25 - 0.45 \cdot V_{\max}^{1.22}, 895, 1005)\,\text{hPa}$, Dvorak T-number via $\text{clip}(1.0 + (V_{\max} - 25)/16.5, 1.0, 8.0)$, and classifies into the 7 IMD categories (`D`: 17–27, `DD`: 28–33, `CS`: 34–47, `SCS`: 48–63, `VSCS`: 64–89, `ESCS`: 90–119, `SuCS`: 120–160 kts).
3. **Spatiotemporal Forecast (`temporal_prediction.py`):** Extrapolates +6h, +12h, +24h, +48h coordinates using track-history deltas or default steering vector $(\Delta\text{lat}=0.35^\circ, \Delta\text{lon}=0.45^\circ)$, intensification up to 18h followed by weakening, uncertainty cone growth $12.0 \cdot (h/6)^{1.3}\,\text{km}$, and wind radii $R_{34} = 120 + 1.8 V$, $R_{50} = \max(0, 2.2(V - 50))$.

---

## 7. Verification & Reproducibility Commands

To reproduce training, figure generation, and backend verification from the project root:

```bash
# 1. Train all 10 models on cyclone_dataset.csv, run ablations, save model + JSON + 6 figures
backend/venv/bin/python backend/train_cyclone_model.py

# 2. Verify satellite pipeline + trained tabular RandomForest/LogisticRegression + FastAPI handlers
cd backend && venv/bin/python test_backend.py
```

Verified test run output after final integration (`backend/test_backend.py` exited with code `0`):
- `Identification`: confidence `0.99`, eye center `(372, 202)`
- `Classification`: `Super Cyclonic Storm`, `155.0 kts`
- `Forecast horizons`: `4` (`+6h`, `+12h`, `+24h`, `+48h`)
- `Metrics overall accuracy`: `0.9198`
- `Tabular positive prediction`: class `1`, probability `1.0`
- `Tabular negative prediction`: class `0`, probability `0.0`
- FastAPI handlers `health_check`, `get_tabular_metrics`, and `predict_tabular` verified.

---

## 8. Suggested Structure, Key Claims & Limitations for Your Research Paper

### 8.1 Recommended Paper Outline
1. **Abstract & Introduction:** Dual challenge of rapid tropical cyclone identification from environmental precursors (tabular meteorological/oceanographic variables) and operational multi-spectral satellite visualization/advisory generation.
2. **Related Work & Benchmark Datasets:** Situate `cyclone_dataset.csv` alongside satellite benchmarks (`TCIR`, `INCYDE`, `IBTrACS`, `TyphoonSat`, `TropiCycloneNet`) referenced in `backend/app/main.py` and `MultiSourceExplorer.jsx`.
3. **Dataset & Leakage Audit:** Detail the 2,000-sample `cyclone_dataset.csv` schema, class balance (1,000/1,000), block ordering, and the discovery that `Pre_existing_Disturbance` has 100% target leakage ($r = 1.0$)—demonstrating why rigorous data auditing is essential before reporting ML accuracy.
4. **Methodology:** Stratified 80/20 split and 10-fold CV across 10 diverse classifiers (probabilistic, linear, kernel, instance-based, tree ensembles, neural MLP) on the 8 non-leaky physical features, plus domain-grouped ablation studies.
5. **Results & Discussion:** Report Table 4.1 (Holdout), Table 4.2 (10-Fold CV), Ablations (Section 5.2), and Feature Importance (Section 5.3) alongside Figures 1–6.
6. **System Implementation:** Describe the FastAPI + React/Leaflet/Recharts TCI web application integrating both real-time tabular ML inference (`/api/predict-tabular`) and interactive satellite track/advisory visualization.
7. **Limitations & Future Work (Important for Academic Honesty):**
   - `cyclone_dataset.csv` exhibits synthetic/cleanly bounded class intervals (especially `Ocean_Depth` $\le 499.64\,\text{m}$ for `Cyclone=1` and non-overlapping/narrowly overlapping feature ranges), resulting in 99.5%–100.0% accuracy across classifiers; external validation on real observational archives (`IBTrACS`, `ERA5`) is needed to measure generalization under noisy real-world atmospheric conditions.
   - The satellite image classification and trajectory forecasting modules (`identification.py`, `classification.py`, `temporal_prediction.py`) currently use deterministic computer-vision heuristics and empirical formulas; replacing them with trained deep learning weights (e.g., ResNet-50 / EfficientNet-B4 on `TCIR`/`INCYDE` and ConvLSTM on `TropiCycloneNet`) is a clear direction for future work.


## 📂 Project Structure

```text
Tropical_Cyclone_Identification_Project/
│
├── Dataset/
│   └── dataset files
│
├── Notebooks/
│   └── project_notebook.ipynb
│
├── src/
│   └── source_code.py
│
├── extracted_first_pdf.txt
├── README.md
└── requirements.txt
```

*Modify the structure to match your actual repository.*

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/bhavishyaverma450/Tropical_Cyclone_Identification_Project.git
```

### 2. Navigate to the project directory

```bash
cd Tropical_Cyclone_Identification_Project
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the project

Open the Jupyter Notebook or Python source files and execute the cells or scripts in the appropriate order.

## 📊 Project Workflow

1. Data Collection
2. Data Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Selection and Engineering
5. Model Development
6. Model Evaluation
7. Result Analysis

## 📈 Expected Outcomes

- Better understanding of tropical cyclone-related meteorological patterns.
- Identification of relevant features for cyclone analysis.
- Data-driven insights into tropical cyclone identification.
- Evaluation of the effectiveness of the implemented methodology.

## 🚀 Future Scope

- Incorporating real-time meteorological data.
- Exploring advanced machine learning and deep learning techniques.
- Improving identification accuracy.
- Developing an interactive visualization dashboard.


## 📄 License

This project is developed for academic and educational purposesu. 
