# Dataset Documentation

This directory is reserved for the dataset used in the Telco Customer Churn Prediction project.

## Dataset Overview

The project uses the IBM Telco Customer Churn sample dataset, which contains customer demographic information, subscribed telecommunications services, account characteristics, billing information and customer churn status.

| Dataset Characteristic | Value |
|---|---:|
| Original customer observations | 7,043 |
| Original variables | 21 |
| Records excluded during cleaning | 11 |
| Cleaned customer observations | 7,032 |
| Original modelling predictors | 19 |
| Target variable | Churn |
| Customer churn rate | 26.58% |
| Problem type | Binary classification |

## Data Source

The dataset originates from IBM's Telco Customer Churn sample project.

- [IBM Source Repository](https://github.com/IBM/telco-customer-churn-on-icp4d)
- [Direct CSV Download](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv)

## Automated Dataset Acquisition

The analysis notebook includes an automated dataset acquisition and validation process.

When the notebook is executed, it:

1. Locates the project directory.
2. Checks whether the dataset exists locally.
3. Validates the dataset dimensions and essential columns.
4. Downloads the original CSV from IBM if the local dataset is missing or fails structural validation.
5. Saves the validated dataset in the appropriate directory.

If a structurally valid local dataset exists, no additional download is required.

An internet connection is required when downloading the dataset for the first time.

## Manual Dataset Setup

Alternatively, download the CSV from the source provided above and save it using the following repository-relative path:

`data/Telco-Customer-Churn.csv`

The analysis notebook is located at:

[notebooks/telco_customer_churn.ipynb](../notebooks/telco_customer_churn.ipynb)

## Data Cleaning and Preparation

The analysis includes:

- Conversion of TotalCharges to numerical values.
- Removal of 11 observations containing missing TotalCharges values.
- Removal of customer identifiers from modelling predictors.
- Conversion of the churn outcome into a binary target variable.
- Categorical encoding through machine learning pipelines.
- Numerical scaling for Logistic Regression.
- Stratified training, validation and testing partitions.

Machine learning preprocessing is fitted on the relevant training subset to reduce the risk of data leakage.

## Data Handling and Provenance

The raw dataset is intentionally excluded from this portfolio repository.

The project's `.gitignore` configuration excludes local CSV files within this directory.

This approach maintains explicit data provenance, avoids unnecessary dataset redistribution and supports reproducible analysis.

## Dataset Limitations

The dataset represents a single telecommunications sample and may not generalise to other providers, customer populations or geographical markets.

The findings should be interpreted as statistical associations and predictive insights rather than evidence of causation.

For the complete methodology, model performance and commercial recommendations, refer to the [main project README](../README.md).
