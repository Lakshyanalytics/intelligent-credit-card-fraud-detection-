# Intelligent Credit Card Fraud Detection & Decisioning System

**An End-to-End Fraud Decision Science Framework for Machine Learning, Risk Scoring & Decision Optimization**

![Python](https://img.shields.io/badge/Python-3.10+-blue) ![Machine Learning](https://img.shields.io/badge/Machine%20Learning-XGBoost-orange) ![Analytics](https://img.shields.io/badge/Analytics-Fraud%20Risk-red) ![Status](https://img.shields.io/badge/Project-Completed-success)

## 1. Project Overview

Credit card fraud presents a significant challenge for financial institutions and payment processors. They must distinguish fraudulent transactions from legitimate customer activity while minimizing financial losses, unnecessary declines, and operational costs.

This project develops an end-to-end **Intelligent Credit Card Fraud Detection and Decisioning System** using machine learning and statistical techniques.

The framework goes beyond conventional fraud classification by incorporating transaction-level risk scoring, feature engineering, imbalanced classification, model evaluation, cost-sensitive decision optimization, and operational monitoring.

The objective is to improve fraud detection effectiveness while balancing fraud prevention, customer experience, and operational efficiency.

## 2. Business Objectives

- **Fraud Detection:** Identify suspicious transactions using machine learning classification models.
- **Risk Discrimination:** Engineer predictive features to distinguish fraudulent and legitimate transaction behaviour.
- **Operational Efficiency:** Prioritize high-risk transactions and optimize manual investigation capacity.
- **Decision Optimization:** Establish risk-based thresholds for automated approvals, manual reviews, and transaction declines.
- **Business Impact:** Evaluate trade-offs between fraud losses, false declines, and manual review costs.

## 3. Dataset

**Source:** [European Credit Card Fraud Detection Dataset – Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

The dataset contains anonymized credit card transactions made by European cardholders over a two-day period.

| Attribute | Description |
|---|---:|
| Total Transactions | 284,807 |
| Legitimate Transactions | 284,315 |
| Fraudulent Transactions | 492 |
| Fraud Percentage | 0.1727% |
| Original Features | 30 |
| Target Variable | Class (1 = Fraud, 0 = Legitimate) |

**Key Variables:**

- `Time`: Seconds elapsed between each transaction and the first transaction.
- `Amount`: Transaction amount.
- `V1–V28`: Anonymized PCA-transformed transaction features.
- `Class`: Binary fraud indicator.

The dataset contains 1,081 duplicate rows, which were identified during data quality assessment. The notebook reports these duplicates but does not remove them.

The extreme class imbalance makes conventional accuracy-based evaluation inadequate, requiring greater emphasis on precision, recall, PR-AUC, and fraud capture.

## 4. Technical Methodology

### A. Exploratory Data Analysis & Data Preparation

- Examined transaction distributions, missing values, duplicate observations, and class imbalance.
- Analyzed differences in transaction amounts and temporal patterns between fraudulent and legitimate transactions.
- Assessed the challenges associated with highly imbalanced fraud classification.

### B. Feature Engineering

Developed additional transaction-level features to improve predictive discrimination:

- **Hour of Day:** Extracted transaction timing information.
- **Cyclical Time Encoding:** Applied sine and cosine transformations to capture periodic transaction behaviour.
- **Log Transaction Amount:** Reduced skewness in transaction amount distribution.
- **Zero-Amount Indicator:** Captured transactions with zero monetary value.

The feature engineering process increased the modelling feature set from 30 to **35 features**.

### C. Chronological Train-Validation-Test Split

Implemented a time-ordered split to simulate a more realistic transaction scoring environment and reduce temporal leakage.

| Dataset | Transactions | Fraud Cases | Fraud Rate |
|---|---:|---:|---:|
| Training | 199,364 | 384 | 0.1926% |
| Validation | 42,721 | 56 | 0.1311% |
| Test | 42,722 | 52 | 0.1217% |

### D. Model Development

Developed and compared three machine learning classification models:

| Model | Purpose |
|---|---|
| Logistic Regression | Interpretable baseline model |
| Random Forest | Captures nonlinear relationships and feature interactions |
| XGBoost | Gradient boosting-based fraud classification |

Class imbalance was addressed through class weighting, including `scale_pos_weight` in XGBoost.

The calculated XGBoost positive-class weight was **518.18**, reflecting the significant imbalance in the training data.

## 5. Model Performance & Results

The models were evaluated on the validation dataset using metrics particularly relevant to imbalanced fraud detection.

### Validation Performance

| Metric | Logistic Regression | Random Forest | XGBoost |
|---|---:|---:|---:|
| ROC-AUC | 0.9830 | 0.9874 | **0.9892** |
| PR-AUC | 0.8458 | **0.8649** | 0.8493 |
| Recall at 0.50 | 0.9286 | 0.7500 | 0.8393 |
| Precision at 0.50 | 0.0327 | **1.0000** | 0.6812 |
| Brier Score | 0.0299 | **0.0004** | 0.0007 |
| Training Time (sec) | 8.35 | 305.37 | 13.37 |

**Model Selection: Random Forest**

Random Forest was selected based on its highest validation PR-AUC of **0.8649**, indicating the strongest precision-recall performance among the three candidates.

Although XGBoost achieved the highest ROC-AUC of 0.9892, Random Forest delivered a better PR-AUC and Brier score on the validation dataset.

The comparison highlights why model selection for highly imbalanced fraud detection should consider multiple performance metrics rather than relying exclusively on ROC-AUC.

### Final Out-of-Time Test Performance

The selected Random Forest model was evaluated on the unseen chronological test dataset.

| Metric | Test Result |
|---|---:|
| Selected Model | Random Forest |
| ROC-AUC | **0.9657** |
| PR-AUC | **0.7781** |
| Brier Score | **0.0005** |

The model maintained strong ranking performance on unseen transactions, although the lower test PR-AUC compared with validation indicates some deterioration in precision-recall performance.

## 6. Cost-Sensitive Decision Optimization

A key component of this project is converting predicted fraud probabilities into actionable business decisions.

Developed a three-tier transaction decisioning framework:

| Risk Category | Recommended Action |
|---|---|
| Low Risk | Approve |
| Medium Risk | Manual Review |
| High Risk | Decline |

Instead of using a single classification threshold, two separate thresholds were optimized using an illustrative economic cost framework.

**Business Cost Assumptions:**

| Cost Component | Assumed Cost |
|---|---:|
| Fraudulent Transaction Approved | 200 |
| Legitimate Transaction Declined | 20 |
| Manual Transaction Review | 3 |

The threshold optimization incorporated a constraint limiting manual review volume to a maximum of 10% of transactions.

### Optimized Validation Decision Policy

The model selected the following thresholds using validation data:

| Decision Parameter | Result |
|---|---:|
| Review Threshold | 0.0674 |
| Decline Threshold | 0.3809 |
| Fraud Capture Rate | 89.29% |
| Review Volume | 185 transactions |
| Review Rate | 0.43% |
| Estimated Total Decision Cost | 1,755 |

### Final Test Decisioning Results

The optimized thresholds were frozen and applied to the unseen test dataset.

| Decisioning Metric | Test Result |
|---|---:|
| Total Transactions | 42,722 |
| Transactions Approved | 42,531 |
| Transactions Sent for Review | 146 |
| Transactions Declined | 45 |
| Fraudulent Transactions Captured | 82.69% |
| Fraudulent Transactions Approved | 9 |
| Legitimate Transactions Declined | 6 |
| Manual Review Rate | 0.34% |
| Decline Rate | 0.11% |
| Approval Rate | 99.55% |
| Estimated Total Decision Cost | 2,358 |

**Key Observation:** The optimized policy intercepted 82.69% of fraudulent transactions through review or decline actions while sending only 0.34% of total test transactions for manual review.

The results demonstrate how probability-based thresholds can translate model predictions into operational decisions while accounting for review capacity and business costs.

*Note: These costs are illustrative modelling assumptions, not actual client economics or realized financial savings. The decision framework also simplifies manual review outcomes and should be calibrated using real business data before production deployment.*

## 7. Manual Review Queue & Operational Capacity

Fraud detection performance was also evaluated under different manual investigation capacity constraints.

Transactions were ranked by predicted fraud probability to identify the highest-risk cases for investigation.

### Fraud Capture at Different Review Capacities

| Top Transactions Reviewed | Transactions Reviewed | Frauds Captured | Queue Precision | Share of Test Fraud Captured |
|---|---:|---:|---:|---:|
| 0.10% | 42 | 38 | 90.48% | 73.08% |
| 0.25% | 106 | 41 | 38.68% | 78.85% |
| 0.50% | 213 | 43 | 20.19% | 82.69% |
| 1.00% | 427 | 44 | 10.30% | 84.62% |
| 2.00% | 854 | 44 | 5.15% | 84.62% |
| 5.00% | 2,136 | 44 | 2.06% | 84.62% |
| 10.00% | 4,272 | 46 | 1.08% | 88.46% |

**Key Observation:** Reviewing just the highest-risk 0.10% of transactions captured 73.08% of all fraudulent transactions in the test dataset, with a queue precision of 90.48%.

This demonstrates the value of risk-ranked investigation queues when manual review resources are limited.

## 8. Model Explainability

Model explainability is important for understanding the factors influencing fraud predictions and supporting analyst investigation.

The notebook includes an optional SHAP explanation workflow configured for XGBoost.

However, Random Forest was selected as the final model based on validation PR-AUC. Therefore, the notebook did not generate an actual SHAP summary for the selected model.

Further work can incorporate model-appropriate SHAP explanations or permutation feature importance to identify the strongest predictors in the final Random Forest model.

## 9. Segment-Level Fraud Analysis

Fraud risk and model behaviour were evaluated across transaction amount and time segments.

### Transaction Amount Segments

| Amount Segment | Transactions | Fraud Rate |
|---|---:|---:|
| Q1 – Lowest | 8,545 | 0.2341% |
| Q2 | 8,544 | 0.1053% |
| Q3 | 8,544 | 0.0234% |
| Q4 | 8,544 | 0.0936% |
| Q5 – Highest | 8,545 | 0.1521% |

The lowest and highest transaction amount segments exhibited higher observed fraud rates than the middle amount segments.

This indicates that fraud risk is not necessarily concentrated only in high-value transactions.

### Hourly Fraud Patterns

| Hour | Transactions | Fraud Rate |
|---|---:|---:|
| 18 | 8,163 | 0.2205% |
| 19 | 7,655 | 0.1568% |
| 20 | 7,776 | 0.1286% |
| 21 | 7,808 | 0.0256% |
| 22 | 6,464 | 0.0928% |
| 23 | 4,856 | 0.0824% |

The highest observed fraud rate in these hourly segments occurred at 18:00, followed by 19:00 and 20:00.

These patterns highlight the potential value of incorporating temporal behaviour into transaction risk assessment.

## 10. Monitoring & Model Governance

Implemented Population Stability Index (PSI) to compare feature distributions between training and test datasets.

### Highest PSI Values

| Feature | PSI |
|---|---:|
| Time | 12.4339 |
| hour_of_day | 9.0541 |
| hour_cos | 7.6524 |
| hour_sin | 7.3377 |
| V1 | 1.0140 |
| V3 | 0.7505 |
| V28 | 0.5325 |
| V11 | 0.3394 |
| V25 | 0.2863 |
| V12 | 0.2175 |

The particularly high PSI values for transaction time and its derived features reflect the chronological separation between the training and test periods.

These values should therefore be interpreted in the context of the time-based split rather than automatically treated as evidence of production model drift.

In a production environment, monitoring should incorporate:

- Feature distribution changes.
- Model performance deterioration.
- Changes in fraud prevalence.
- Precision and recall trends.
- Approval, decline, and manual review rates.
- Changes in customer and transaction behaviour.

## 11. Technology Stack

| Category | Tools & Technologies |
|---|---|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Statistical Analysis | ROC-AUC, PR-AUC, Precision, Recall, KS, Gini |
| Explainable AI | SHAP (optional workflow) |
| Visualization | Matplotlib, Seaborn |
| Database | SQL |
| Development Environment | Google Colab |

## 12. Production Feature Engineering & Future Enhancements

The public benchmark dataset provides anonymized PCA-transformed features and does not contain customer, card, merchant, device, or IP identifiers.

To extend the framework towards a production-oriented fraud decisioning environment, potential enhancements include:

- **Transaction Velocity Modelling:** Rolling transaction counts and monetary aggregates across different time windows.
- **Device & Network Intelligence:** Device fingerprinting, IP addresses, geolocation, and linked-account information.
- **Advanced Machine Learning:** LightGBM, CatBoost, Isolation Forest, and neural network-based fraud detection.
- **Unsupervised Anomaly Detection:** Identification of emerging fraud patterns not represented in historical labelled data.
- **Real-Time Scoring:** Development of an API-based transaction scoring and decisioning pipeline.
- **Model Monitoring:** Automated drift detection, performance tracking, and champion-challenger evaluation.
- **Model Explainability:** SHAP and permutation importance analysis for the selected production model.

## 13. SQL-Based Feature Engineering

The project also outlines an illustrative SQL-based approach to transaction-level feature extraction for a production fraud detection environment.

Potential features include:

- **Transaction Velocity:** Number of transactions initiated by a card within a defined time window.
- **Cumulative Transaction Amount:** Total transaction value over rolling periods.
- **Device Diversity:** Number of distinct devices associated with a card over a specified period.

These features can help identify unusual transaction frequency, spending behaviour, and device usage patterns.

*Note: The SQL examples are illustrative. The source dataset does not contain the underlying card, merchant, or device identifiers required to calculate these features.*

## 14. Conclusion

This project demonstrates an integrated approach to fraud analytics, combining predictive modelling, statistical evaluation, feature engineering, cost-sensitive decision optimization, and operational monitoring.

The Random Forest model achieved a test ROC-AUC of 0.9657 and PR-AUC of 0.7781. The optimized decision policy captured 82.69% of test-set fraud while routing only 0.34% of transactions for manual review.

Rather than treating fraud detection as an isolated classification problem, the framework approaches it as a **business decision science problem**, where model performance must translate into better fraud prevention, more efficient investigations, and fewer unnecessary interruptions to legitimate customers.

---

**Author:** Lakshya Rana  
**Domain:** Fraud Analytics | Credit Risk | Machine Learning | Decision Science  
**Environment:** Google Colab

## Repository Structure

```text
intelligent-credit-card-fraud-detection/
│
├── Credit_Fraud_Risk.ipynb
│
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open `Credit_Fraud_Risk.ipynb` in Google Colab.
3. Install the required dependencies using the setup cell.
4. Download the [European Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).
5. Upload `creditcard.csv` when prompted by the notebook.
6. Execute the notebook sequentially.
7. Review model performance, optimized decision thresholds, manual review capacity, and business analytics outputs.
