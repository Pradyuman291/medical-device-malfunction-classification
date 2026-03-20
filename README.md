# medical-device-malfunction-classification
Advanced Analytics project — classifying medical device malfunction outcomes across 1.3M records using Logistic Regression, LDA &amp; Lasso in R. Queen's University Belfast 2024.
# Medical Device Malfunction Classification — Advanced Analytics Project

**Author:** Pradyuman Kumar (Student ID: 40425764)  
**Institution:** Queen's University Belfast — MSc Business Analytics  
**Date:** March 2024

---

## Project Overview

This project applies advanced machine learning classification techniques to a large-scale medical device reporting dataset containing **1,388,346 records across 77 variables**. The objective is to predict whether a reported product issue will result in a **malfunction** or a **non-malfunction** outcome — a binary classification problem with real-world implications for patient safety and product quality monitoring.

---

## Dataset

- **Source:** FDA-style medical device adverse event reporting data (panel data)
- **Size:** 1,388,346 rows × 77 variables
- **Target variable:** `Proudct.issue.consequence` — binary (Malfunction = 1, Non-Malfunction = 0)
- **Key features:** Product code, brand name, manufacturer details, reporter job code, source type, issue type, field description, event date

---

## What This Project Does

### 1. Data Preprocessing
- Imports and inspects a large-scale panel dataset (1.3M+ records)
- Recodes target variable into binary format (Malfunction vs. Non-Malfunction)
- Converts categorical variables to factor type
- Filters product-specific subsets (e.g. product code "MDS") for targeted modelling
- Removes redundant columns and prepares model matrices for regularised regression

### 2. Exploratory Data Analysis
- Bar plots for categorical distributions (consequences, product codes, field descriptions)
- Violin plots for source type vs. product field distribution
- Graphical exploration of predictor variable relationships with the target

### 3. Feature Selection — Lasso Regularisation
- Applies **Lasso (L1) regression** with 10-fold cross-validation to identify the most predictive features
- Plots coefficient paths and cross-validation error curves
- Extracts non-zero coefficients to identify the key predictors
- Visualises top 20 most important predictor variables
- **Lasso model accuracy: 96.08%**

### 4. Classification Models Built

| Model | Accuracy | Notes |
|---|---|---|
| Lasso Logistic Regression | 96.08% | Feature selection + regularisation |
| Logistic Regression | 97.21% | Full predictor set, 80/20 train-test split |
| Linear Discriminant Analysis (LDA) | 96.00% | Kappa: 0.6554 (substantial agreement) |

### 5. Model Evaluation
- Confusion matrices for all models
- ROC curves with AUC scores
- Accuracy, Kappa, Precision and Recall metrics
- K-fold cross-validation comparing Logistic Regression vs. LDA
- Mean error rate comparison across models

---

## Technologies Used

- **Language:** R (R Markdown / .Rmd)
- **Key Libraries:** `glmnet`, `caret`, `MASS`, `pROC`, `ggplot2`, `dplyr`, `kableExtra`, `dlookr`, `openxlsx`

---

## How to Run

1. Clone this repository
2. Place `output_40425764.csv` in your working directory and update the file path in the script
3. Open `Advanced_Analytics_final_.Rmd` in RStudio
4. Install required packages if not already installed:
```r
install.packages(c("dplyr", "readxl", "openxlsx", "dlookr", "pROC",
                   "ggplot2", "kableExtra", "glmnet", "caret", "MASS"))
```
5. Click **Knit** in RStudio to run the full analysis and generate the Word document output

---

## Key Findings

- Logistic Regression achieved the highest accuracy at **97.21%**, outperforming LDA and Lasso
- Lasso regularisation successfully reduced the feature space, identifying the most significant predictors of malfunction outcomes
- LDA produced a Kappa score of 0.6554, indicating substantial agreement between predicted and actual classifications
- Product code, manufacturer details and reporter job type were among the strongest predictors of malfunction outcomes

---

## Project Context

This project was completed as part of the Advanced Analytics module at Queen's University Belfast (MSc Business Analytics, 2023–2024). It demonstrates the application of statistical learning methods to a real-world healthcare dataset, covering the full analytics pipeline from raw data ingestion through to model evaluation and interpretation.
