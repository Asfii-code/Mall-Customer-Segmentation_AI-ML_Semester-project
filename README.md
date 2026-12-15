# Mall-Customer-Segmentation_AI-ML_Semester-project
 Mall Customer Segmentation — AI Semester Project

## Overview
This project uses K-Means clustering (unsupervised machine learning) to segment mall customers based on:
- Age
- Annual Income (k$)
- Spending Score (1–100)

The Streamlit application includes an overview dashboard, cluster visualisation, segment profiles, a customer segment prediction form, and CSV export.

## Requirements
- Python 3.9+
- pandas
- numpy
- matplotlib
- scikit-learn
- streamlit



## Dataset
The app generates a reproducible demonstration dataset automatically. To use another dataset, upload a CSV with these exact column names:
- `Age`
- `Annual Income (k$)`
- `Spending Score (1-100)`

A `CustomerID` and `Gender` column are optional. The app ignores other columns for clustering.

## Algorithm
K-Means partitions the scaled feature data into K clusters. StandardScaler is used because income and spending score have different numeric scales. PCA is used only to project the data into two dimensions for visualisation. The silhouette score gives a rough measure of cluster separation.



## Important academic note
The included data is synthetic demo data, not a real mall's customer records. For a final submission, consider replacing it with a lecturer-approved public Mall Customers dataset and clearly cite its source.
