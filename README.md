# Comprehensive Machine Learning Full Pipeline on Heart Disease UCI Dataset

This repository provides a comprehensive end-to-end machine learning pipeline for analyzing and predicting heart disease using the popular UCI Heart Disease dataset. The project covers the full workflow: data loading, cleaning, preprocessing, feature engineering, exploratory analysis, model building, optimization, and evaluation.

## Table of Contents

- [Overview](#overview)
- [Dataset Description](#dataset-description)
- [Pipeline Steps](#pipeline-steps)
  - [1. Data Loading](#1-data-loading)
  - [2. Data Cleaning & Processing](#2-data-cleaning--processing)
  - [3. Exploratory Data Analysis](#3-exploratory-data-analysis)
  - [4. Feature Engineering](#4-feature-engineering)
  - [5. Data Preprocessing](#5-data-preprocessing)
  - [6. Modeling](#6-modeling)
  - [7. Model Evaluation](#7-model-evaluation)
  - [8. Model Optimization](#8-model-optimization)
- [Requirements](#requirements)
- [How to Run](#how-to-run)
- [Acknowledgments](#acknowledgments)

---

## Overview

This project demonstrates a full ML pipeline for heart disease prediction, leveraging several datasets (Cleveland, Hungarian, Switzerland, and VA) from the UCI repository. The notebook walks through all essential steps for building robust machine learning solutions, from data wrangling to model selection and evaluation.

## Dataset Description

The UCI Heart Disease dataset contains medical information from patients, including demographic, clinical, and laboratory features. The combined dataset in this project has 920 rows and 14 columns after concatenation and cleaning.

**Key Features:**

- `age`: Age in years
- `sex`: Sex (1 = male; 0 = female)
- `cp`: Chest pain type (1-4)
- `trestbps`: Resting blood pressure (mm Hg)
- `chol`: Serum cholesterol (mg/dl)
- `fbs`: Fasting blood sugar > 120 mg/dl (1 = true; 0 = false)
- `restecg`: Resting electrocardiographic results (0-2)
- `thalach`: Maximum heart rate achieved
- `exang`: Exercise-induced angina (1 = yes; 0 = no)
- `oldpeak`: ST depression induced by exercise relative to rest
- `slope`: Slope of the peak exercise ST segment (1-3)
- `ca`: Number of major vessels colored by fluoroscopy (0-3)
- `thal`: Thalassemia (3 = normal; 6 = fixed defect; 7 = reversible defect)
- `target`: Diagnosis of heart disease (0 = absence, 1 = presence)

## Pipeline Steps

### 1. Data Loading

- Multiple datasets (Cleveland, Hungarian, Switzerland, VA) are loaded and concatenated into a single DataFrame.
- Each file is provided with column names for clarity.

### 2. Data Cleaning & Processing

- Non-standard values (such as `'?'`) are replaced with `NaN`.
- Missing value analysis is performed, and missing values are imputed:
  - Median values are used for continuous features.
  - Mode is used for categorical features.
- Data types are converted as necessary.
- Outliers and invalid data (e.g., implausible blood pressure or cholesterol values) are handled.
- Duplicates are removed.
- The target column is binarized: 0 = no heart disease, 1 = presence of heart disease.

### 3. Exploratory Data Analysis

- Summary statistics and unique value counts are computed for all columns.
- Missing data percentages and value distributions are explored.

### 4. Feature Engineering

- Categorical features are encoded using one-hot encoding (`pd.get_dummies`).
- The resulting dataset includes both original and encoded features, ready for ML models.

### 5. Data Preprocessing

- All features are scaled using `StandardScaler` for effective model training.
- The processed feature set is split into features (`X`) and the target (`y`).

### 6. Modeling

The pipeline includes a variety of supervised and unsupervised models:

**Supervised Models:**
- Logistic Regression
- Support Vector Machines (SVC, LinearSVC)
- Decision Tree Classifier
- Random Forest Classifier

**Unsupervised Models:**
- K-Means Clustering
- Agglomerative Clustering

**Dimensionality Reduction & Feature Selection:**
- Principal Component Analysis (PCA)
- Recursive Feature Elimination (RFE)
- SelectKBest and chi-squared tests

### 7. Model Evaluation

- Standard metrics are used: accuracy, precision, recall, F1-score, ROC curve, and AUC.
- Evaluation is performed using train-test splits and cross-validation.

### 8. Model Optimization

- Hyperparameter tuning via Grid Search and Randomized Search (`GridSearchCV`, `RandomizedSearchCV`).

## Requirements

- Python 3.7+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

Install requirements with:

```bash
pip install -r requirements.txt
```

(Add a `requirements.txt` if needed.)

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/M-Medhat25/Comprehensive-Machine-Learning-Full-Pipeline-on-Heart-Disease-UCI-Dataset.git
   cd Comprehensive-Machine-Learning-Full-Pipeline-on-Heart-Disease-UCI-Dataset
   ```

2. Make sure you have the dataset files as referenced in the notebook, or adjust the file paths accordingly.

3. Open and run `Project.ipynb` in Jupyter Notebook or JupyterLab:
   ```bash
   jupyter notebook Project.ipynb
   ```

4. Follow the cells in order for a full demonstration of the pipeline.

## Acknowledgments

- UCI Machine Learning Repository for providing the Heart Disease dataset.
- scikit-learn, pandas, numpy, matplotlib, and seaborn for the scientific Python ecosystem.

---

**Author:** [M-Medhat25](https://github.com/M-Medhat25)
