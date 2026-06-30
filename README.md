# Logistic Regression (Ridge & Lasso) on Breast Cancer Dataset

##  Project Overview

This project demonstrates the implementation of **Logistic Regression**,
**Ridge Logistic Regression (L2 Regularization)**, and **Lasso Logistic
Regression (L1 Regularization)** using the Breast Cancer Wisconsin
dataset from Scikit-learn.

The objective is to compare the performance of different regularization
techniques and understand how Lasso can perform feature selection by
reducing some feature coefficients to zero.

------------------------------------------------------------------------

##  Dataset

-   **Dataset:** Breast Cancer Wisconsin Dataset
-   **Source:** Scikit-learn (`load_breast_cancer()`)

The dataset contains: - 569 samples - 30 numerical features - Binary
target variable: - **0:** Malignant - **1:** Benign

------------------------------------------------------------------------

##  Project Workflow

1.  Import required libraries
2.  Load Breast Cancer dataset
3.  Create Pandas DataFrame
4.  Perform Exploratory Data Analysis (EDA)
5.  Visualize target distribution
6.  Plot correlation heatmap
7.  Split data into training and testing sets
8.  Standardize features using `StandardScaler`
9.  Train three models:
    -   Standard Logistic Regression
    -   Ridge Logistic Regression (L2)
    -   Lasso Logistic Regression (L1)
10. Make predictions
11. Compare model accuracies
12. Generate Classification Report
13. Analyze Lasso coefficients
14. Visualize feature coefficients

------------------------------------------------------------------------

##  Exploratory Data Analysis

-   Target class distribution
-   Correlation heatmap

##  Models Used

-   Logistic Regression
-   Ridge Logistic Regression (L2)
-   Lasso Logistic Regression (L1)

##  Evaluation Metrics

-   Accuracy
-   Precision
-   Recall
-   F1-Score
-   Classification Report

##  Libraries

-   Python
-   NumPy
-   Pandas
-   Matplotlib
-   Seaborn
-   Scikit-learn

##  Future Improvements

-   Hyperparameter tuning
-   Cross-validation
-   ROC-AUC
-   Confusion Matrix
-   Streamlit Deployment

