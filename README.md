# Parkinsons Disease Prediction using SVM

## Overview
This project builds a machine learning model to predict Parkinson’s disease using biomedical voice measurements. A Support Vector Machine (SVM) with a linear kernel is used for classification.

## Dataset
- File: `parkinsons.data`
- Target column: `status`
  - 1 → Parkinson’s disease
  - 0 → Healthy

## Workflow
1. Load dataset using pandas
2. Perform basic data checks (shape, null values, statistics)
3. Split features and target
4. Train-test split (80/20)
5. Standardize features using StandardScaler
6. Train SVM model
7. Evaluate using accuracy score
8. Test with custom input data

## Model
- Algorithm: Support Vector Machine (SVM)
- Kernel: Linear
