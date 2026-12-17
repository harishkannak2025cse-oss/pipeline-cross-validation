# Pipeline and Cross-Validation

## Overview
This project demonstrates a leak-free machine learning pipeline
using the German Credit Risk dataset.

## Technologies
- Python
- Pandas
- Scikit-learn
- Google Colab

## Methods
- StandardScaler
- OneHotEncoder
- ColumnTransformer
- Logistic Regression
- Stratified 5-Fold Cross-Validation

## Final Test Results
- Accuracy: 75%
- Precision: 55.8%
- Recall: 80%
- F1 Score: 65.8%
- Balanced Accuracy: 76.4%

## Leakage Prevention
Preprocessing is included inside the pipeline and fitted separately
within each cross-validation training fold. The test set is reserved
for final evaluation.
