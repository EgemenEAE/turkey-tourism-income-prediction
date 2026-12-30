# Positive and Negative Factors of Tourism in Turkey

**Course:** VBA111E — Data Science & Analytics Final Project (Istanbul Technical University)  
**Authors:** Egemen Güngör (070250528) & Efe Çakar (070250502)  
**Data Source:** Turkish Statistical Institute (TÜİK)

---

## Project Overview

Tourism is a major driver of Turkey's economy. Following the **CRISP-DM** workflow, this project investigates quantitative relationships in Turkish tourism using official TÜİK datasets, strictly evaluated with **MAE** and **MSE** under leakage-free chronological splits.

The repository contains two complementary analyses:
1. **Monthly Tourism Income Prediction (`Jan 2025 – Sep 2026`):** Predicting monthly tourism revenue (`Income_M_USD`) from monthly departing visitor counts (`Visitors_M`) using **Degree-2 Polynomial Regression**.
2. **Annual Tourism Expenditure Analysis (`2012 – 2025`):** Segmenting spending categories with **K-Means Clustering** and modeling `Food & Beverage` expenditure from `Accommodation` expenditure via **Proportional Linear Regression**.

---

## Repository Structure

```text
├── Tourism_Income_Regression_Model_Week12_Fixed.ipynb         # Monthly income regression (Baseline, Linear, Poly-2)
├── Tourism_Expenditure_Clustering_and_Regression_Week12.ipynb # Category K-Means clustering & annual expenditure regression
├── Aylık turizm geliri.xls                                    # Raw TÜİK monthly tourism income dataset
├── Harcama Türlerine Göre Turizm Gideri.xls                   # Raw TÜİK expenditure by category dataset
├── Positive and Negative Factors of Tourism in Turkey.pdf     # Final presentation slides
└── Week_12_Project_One_Pager_Final.pdf                        # One-page project summary
```

> **Presentation & Live Demo Video:** [Add your Google Drive / YouTube link here]

---

## 1. Monthly Tourism Income Prediction (Polynomial Regression)

### Data Cleaning & Leakage Prevention
* **Rows:** 30 raw rows → **21 clean monthly rows** (`Jan 2025 – Sep 2026`), with 9 quarterly/annual total and footnote rows removed (`0` missing values).
* **Leakage Control:** Dropped `Per_Capita_USD` from model inputs because it is directly derived from the target (`Income / Visitors`).
* **Chronological Split (~60/20/20, no shuffling):**
  * **Train:** Jan – Dec 2025 (12 months — full seasonal cycle)
  * **Validation:** Jan – May 2026 (5 months — model & setting selection)
  * **Test:** Jun – Sep 2026 (4 months — single hold-out evaluation)

### Validation Results (Jan – May 2026)

| Model | Validation MAE (M USD) | Validation MSE ((M USD)²) |
| :--- | :---: | :---: |
| Baseline (2025 Mean: 5,435.90) | 1,552.48 | 3,171,317.28 |
| Simple Linear Regression | 101.65 | 15,943.84 |
| **Degree-2 Polynomial (Selected)** | **79.09** | **12,614.27** |
| Degree-2 Polynomial (No Intercept) | 110.73 | 18,448.58 |

**Fitted Equation (trained on 2025 only):**
```text
Income = 357.45 + 872.44x + 13.34x²
```
*(where `x` = monthly visitors in millions, `Income` = monthly tourism income in million USD)*

### Hold-Out Test Results (Jun – Sep 2026)
* **Test MAE:** `447.18 M USD` | **Test MSE:** `253,980.85 (M USD)²`
* **Key Finding:** The model accurately predicted June 2026 (error: `+47.28 M USD`) but systematically underestimated peak summer months (e.g., August 2026 observed `9,560.17` vs. estimate `8,988.02`, error `+572.15 M USD`). This reflects a real-world increase in per-capita tourist spending during summer 2026 that visitor volume alone cannot capture.

---

## 2. Tourism Expenditure Analysis (Clustering & Regression)

### Data Cleaning
* Removed 3 unspecified/unnecessary categories → **14 raw → 11 cleaned categories**.
* Excluded **2020** (COVID-19 anomaly) and **2026** (incomplete year) → **15 raw → 13 cleaned years (`2012 – 2025`)**.

### K-Means Clustering (2012 – 2025 Category Shares)

| Run | Clusters (`K`) | MAE (%) | MSE (%²) |
| :--- | :---: | :---: | :---: |
| Baseline | `K = 1` | 8.07 | 92.17 |
| First Model | `K = 2` | 2.79 | 10.13 |
| **Selected Model** | **`K = 3`** | **1.57** | **5.17** |

* **Tier 1 — Core Drivers (Centroid `23.90%`):** Food & Beverage, Accommodation, Package Tour Expenditures
* **Tier 2 — Mid-Tier Spending (Centroid `6.18%`):** Souvenirs, International & Local Transport, Clothes & Shoes
* **Tier 3 — Niche / Low-Share (Centroid `0.95%`):** GSM Roaming, Sports/Education/Culture, Health, Tour Services

### Annual Expenditure Regression (`Food & Beverage` ~ `Accommodation`)
* **Chronological Split:** Train `2012–2019` (8 yrs) | Validation `2021–2023` (3 yrs) | Test `2024–2025` (2 yrs)
* **Validation Comparison:** Baseline MAE `668.75` → Linear (with intercept) MAE `216.55` → **Proportional Linear (`fit_intercept=False`) MAE `140.32 M USD`** (MSE `27,502.99`, learned ratio `1.194`).
* **Hold-Out Test (`2024–2025`):** Test MAE `206.96 M USD` | Test MSE `65,477.51 (M USD)²`. Negative test errors (`-56.48` in 2024, `-357.44` in 2025) indicate accommodation costs grew faster than food & beverage spending in recent years.

---

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/EgemenEAE/turkey-tourism-income-prediction.git
   cd turkey-tourism-income-prediction
   ```
2. Install required dependencies:
   ```bash
   pip install pandas numpy scikit-learn jupyter xlrd
   ```
3. Open either `.ipynb` file in VS Code or Jupyter Notebook and select **Run All**.

---

## Limitations & Future Work
* **Small Time Series:** Only 21 monthly rows (12 for training) were available in the monthly dataset.
* **Single Input Variable:** Visitor volume has a strong association (`r = 0.9987` in 2025), but association is not causation and misses price/spending shifts.
* **Next Steps:** Incorporate multi-year historical data, explicit seasonality indicators, and leakage-free lagged spending or inflation features.