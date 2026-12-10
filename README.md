# Telco Customer Churn Prediction

### Machine Learning | Predictive Analytics | Business Intelligence | Customer Retention

An end-to-end customer churn prediction project that combines machine learning, statistical analysis and commercial decision-making to support proactive customer retention strategies within the telecommunications industry.

---

## 1. Executive Summary

Customer churn presents a significant commercial challenge for telecommunications providers, affecting recurring revenue, customer lifetime value and long-term business sustainability.

This project investigates customer churn behaviour, develops predictive classification models and evaluates how machine learning can support commercially informed retention decisions.

Rather than focusing exclusively on predictive accuracy, the project explores classification threshold optimisation to balance the costs of missed churners against unnecessary retention interventions.

### Key Results

| Performance Indicator | Result |
|---|---:|
| Customers analysed | 7,032 |
| Customer churn rate | 26.58% |
| Logistic Regression accuracy | 80.6% |
| Logistic Regression ROC-AUC | 0.839 |
| Optimised customer churn recall | 89.51% |
| Additional churners correctly identified | 151 |
| Reduction in missed churners | 75.5% |
| Illustrative misclassification cost reduction | 32.25% |

The estimated cost reduction is based on hypothetical business cost assumptions rather than verified financial savings.

---

## 2. Business Problem

Telecommunications companies operate in highly competitive markets where retaining existing customers is essential to sustainable revenue generation.

This project addresses the following business questions:

- Which customer characteristics are associated with churn?
- Can machine learning identify customers at risk of leaving?
- Which classification model is most suitable for customer retention?
- How can predictive models support the efficient allocation of retention resources?
- How does changing the classification threshold affect potential commercial outcomes?

## 3. Dataset

The project uses the IBM Telco Customer Churn dataset.

[Original dataset source](https://github.com/IBM/telco-customer-churn-on-icp4d)

| Dataset Characteristic | Description |
|---|---|
| Original observations | 7,043 |
| Observations after cleaning | 7,032 |
| Original variables | 21 |
| Original modelling predictors | 19 |
| Target variable | Churn |
| Problem type | Binary classification |
| Training dataset | 75% |
| Testing dataset | 25% |
| Random state | 42 |

The dataset includes customer demographics, subscription information, contract arrangements, service usage, billing information and churn status.

## 4. Analytical Methodology

The project follows a structured analytical workflow:

1. Business problem definition.
2. Data acquisition and validation.
3. Data cleaning and preparation.
4. Exploratory data analysis.
5. Feature engineering and correlation analysis.
6. Stratified train-test splitting.
7. Machine learning preprocessing pipelines.
8. Model training and evaluation.
9. Five-fold stratified cross-validation.
10. Random Forest feature importance analysis.
11. Classification threshold optimisation.
12. Commercial interpretation and recommendations.

Categorical encoding and numerical scaling are fitted within machine learning pipelines to prevent preprocessing information from leaking across training and evaluation datasets.

## 5. Exploratory Data Analysis

### Customer Churn Distribution

Approximately 26.58% of customers in the cleaned dataset had discontinued their telecommunications services.

![Customer Churn Distribution](images/01_churn_distribution.png)

The class imbalance highlights why classification accuracy alone is insufficient when evaluating churn prediction models.

### Customer Tenure

Customers who churn tend to have substantially shorter relationships with the service provider.

![Customer Tenure by Churn](images/02_tenure_by_churn.png)

This suggests opportunities to investigate onboarding, early customer engagement and first-year retention strategies.

### Feature Correlations

Correlation analysis identifies several dimensions associated with customer churn, including tenure, contract structure, internet service type, monthly charges and payment methods.

![Feature Correlations](images/03_feature_correlations.png)

These relationships represent statistical associations rather than causal evidence.

## 6. Machine Learning Models

Two supervised machine learning classification algorithms were developed and evaluated.

### Logistic Regression

- Binary classification.
- Min-Max numerical scaling.
- One-hot categorical encoding.
- Probability-based predictions.
- Classification threshold optimisation.

### Random Forest

- Ensemble learning.
- 2,000 decision trees.
- Bootstrap sampling.
- Out-of-bag evaluation.
- Random feature selection.
- Feature importance analysis.

Both models use integrated preprocessing pipelines and reproducible model configurations.

## 7. Model Performance

The models achieved the following results on the held-out test dataset at the default classification threshold.

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 80.6% | 79.2% |
| Precision | 65.4% | 65.1% |
| Recall | 57.2% | 46.7% |
| F1-score | 0.610 | 0.544 |
| ROC-AUC | 0.839 | 0.840 |
| Average Precision | 0.623 | 0.648 |

The majority-class accuracy baseline was approximately 73.44%.

Logistic Regression demonstrated stronger recall and F1 performance at the default classification threshold, while Random Forest demonstrated slightly stronger probability-ranking performance.

### Confusion Matrices

![Logistic Regression Confusion Matrix](images/04_logistic_regression_confusion_matrix.png)

![Random Forest Confusion Matrix](images/04_random_forest_confusion_matrix.png)

### ROC Curve Analysis

![ROC Curves](images/05_roc_curves.png)

### Precision-Recall Analysis

![Precision Recall Curves](images/06_precision_recall_curves.png)

### Cross-Validation

Five-fold stratified cross-validation was conducted on the training dataset to assess model stability and generalisation.

Preprocessing was fitted independently within each fold, and consistent model configurations were maintained between cross-validation and final model training.

## 8. Feature Importance

Random Forest feature importance analysis identifies several influential dimensions of customer churn prediction.

![Random Forest Feature Importance](images/07_random_forest_feature_importance.png)

Important predictors include:

- Customer tenure.
- Total charges.
- Fibre-optic internet service.
- Monthly charges.
- Contract duration.
- Electronic-check payment methods.

Feature importance scores describe the contribution of predictors to the model, rather than establishing causal relationships.

## 9. Classification Threshold Optimisation

A central objective of this project was to investigate how predictive analytics could support better commercial decisions.

A default classification threshold of 0.50 may not adequately reflect the economics of customer retention.

An illustrative cost structure was introduced:

| Classification Error | Assumed Cost |
|---|---:|
| False negative — missed churner | 5 units |
| False positive — unnecessary intervention | 1 unit |

Candidate thresholds were evaluated using a separate validation dataset derived exclusively from the training data.

A threshold of 0.17 was selected to minimise the illustrative misclassification cost across the evaluated thresholds.

![Threshold Optimisation](images/08_threshold_tradeoffs.png)

### Commercial Impact

The selected threshold was subsequently evaluated on the held-out test dataset.

| Business Indicator | Default Threshold | Optimised Threshold |
|---|---:|---:|
| Classification threshold | 0.50 | 0.17 |
| Churners correctly identified | 267 | 418 |
| Churners missed | 200 | 49 |
| False positives | 141 | 528 |
| Recall | 57.17% | 89.51% |
| Illustrative misclassification cost | 1,141 | 773 |

### Key Outcomes

- Identified 151 additional customers who subsequently churned.
- Reduced missed churners by 75.5%.
- Increased recall by approximately 32.34 percentage points.
- Reduced illustrative misclassification costs by 32.25%.

These improvements were accompanied by 387 additional false positives, highlighting the trade-off between customer identification and operational intervention capacity.

The cost assumptions are illustrative and require validation against actual organisational costs before deployment.

## 10. Business Recommendations

| Business Dimension | Recommended Intervention |
|---|---|
| Early customer lifecycle | Improve onboarding and proactive customer engagement. |
| Contract structure | Test commitment incentives and loyalty programmes. |
| Service experience | Investigate reliability, pricing and customer satisfaction. |
| Billing and payments | Assess payment friction and billing transparency. |
| Customer retention | Prioritise high-risk customers using predictive analytics. |
| Resource allocation | Align classification thresholds with actual intervention costs and capacity. |

These interventions should be evaluated through controlled experiments before widespread implementation.

## 11. Technical Skills Demonstrated

| Competency | Application |
|---|---|
| Python programming | End-to-end analytical workflow |
| Pandas and NumPy | Data preparation and manipulation |
| Matplotlib | Statistical and business visualisation |
| Scikit-learn | Machine learning development |
| Statistical analysis | Correlation and customer behaviour analysis |
| Feature engineering | Categorical encoding and numerical scaling |
| Machine learning pipelines | Leakage-aware preprocessing |
| Model validation | Stratified splitting and cross-validation |
| Predictive analytics | Customer churn risk prediction |
| Business analytics | Cost-sensitive decision-making |
| Analytical communication | Commercial interpretation and recommendations |
| Reproducibility | Automated dataset validation and portable project paths |

## 12. Technologies Used

| Technology | Version |
|---|---|
| Python | 3.14.4 |
| NumPy | 2.5.0 |
| Pandas | 3.0.3 |
| Matplotlib | 3.11.0 |
| Scikit-learn | 1.9.0 |
| Jupyter | 1.1.1 |
| IPykernel | 7.3.0 |
| Jinja2 | 3.1.6 |

### Development Environment

- Visual Studio Code
- macOS
- Jupyter Notebook
- Git and GitHub

The project was developed and successfully executed using
the environment specified above.

## 13. Repository Structure

```text
telco-customer-churn-prediction/
├── data/
│   └── README.md
├── images/
│   └── Analytical visualisations
├── notebooks/
│   └── telco_customer_churn.ipynb
├── requirements.txt
└── README.md
```

## 14. Reproducing the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/SsPhiri/telco-customer-churn-prediction.git
```

### Step 2: Navigate to the project folder

```bash
cd telco-customer-churn-prediction
```

### Step 3: Install the required dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 4: Open the notebook

Open the following file using Jupyter Notebook or Visual Studio Code with Jupyter support:

```text
notebooks/telco_customer_churn.ipynb
```

### Step 5: Execute the notebook

Restart the kernel and run all notebook cells sequentially.

The notebook automatically locates the project directory, validates the dataset and downloads the required CSV file if it is missing or invalid.

An internet connection is required for the initial dataset download when no valid local copy is available.

## 15. Limitations and Future Development

The analysis is subject to several limitations, including dataset representativeness, feature redundancy, hypothetical business costs and the absence of temporal validation.

Future development opportunities include:

- Hyperparameter optimisation.
- Independent Random Forest threshold optimisation.
- Probability calibration.
- SHAP-based model explainability.
- Customer lifetime value modelling.
- Interactive business intelligence dashboards.
- Model deployment through an API.
- Automated data and model monitoring.
- Controlled retention experiments.

## 16. Project Background

This project originated as a Data Science capstone project and was subsequently extended into a comprehensive portfolio case study, incorporating improved machine learning methodology, reproducibility, model validation and commercial decision-support analysis.

## 17. About the Author

**Sebetja Success Phiri**

Data Science & Analytics | Business Intelligence | Business Innovation

My interests lie at the intersection of data science, business strategy, technology and innovation, with a focus on translating analytical insights into practical solutions that support organisational decision-making and sustainable development.

---

*From data to insight. From insight to informed decisions.*
