# Intelligent Credit Card Fraud Detection & Decisioning System

**An End-to-End Machine Learning Framework for Fraud Detection, Risk Scoring & Decision Optimization**

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-XGBoost-orange)
![Analytics](https://img.shields.io/badge/Analytics-Fraud%20Risk-red)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 1. Project Overview

Credit card fraud presents a significant challenge for financial institutions and payment processors, requiring them to distinguish fraudulent transactions from legitimate customer activity while minimizing financial losses and unnecessary transaction declines.

This project develops an end-to-end **Intelligent Credit Card Fraud Detection and Decisioning System** using machine learning and advanced statistical techniques.

The framework goes beyond conventional fraud classification by incorporating transaction-level risk scoring, feature engineering, imbalanced classification techniques, model explainability, and cost-sensitive decision optimization.

The ultimate objective is to improve fraud detection effectiveness while balancing fraud prevention, customer experience, operational efficiency, and business profitability.

## 2. Business Objectives

The project addresses five key business objectives:

- **Fraud Detection:** Identify suspicious transactions using machine learning classification models.
- **Risk Discrimination:** Engineer predictive features to distinguish fraudulent and legitimate transaction behaviour.
- **Operational Efficiency:** Prioritize high-risk transactions and optimize manual investigation capacity.
- **Decision Optimization:** Establish risk-based thresholds for automated approvals, manual reviews, and transaction declines.
- **Business Impact:** Quantify the trade-offs between fraud losses, false declines, and manual review costs.

## 3. Dataset

**Source:** European Credit Card Fraud Detection Dataset (ULB)

The dataset contains anonymized credit card transactions made by European cardholders over a two-day period.

| Attribute | Description |
|---|---|
| Total Transactions | 284,807 |
| Fraudulent Transactions | 492 |
| Legitimate Transactions | 284,315 |
| Fraud Percentage | Approximately 0.172% |
| Features | 30 |
| Target Variable | Class (1 = Fraud, 0 = Legitimate) |

**Key Variables:**
- `Time`: Seconds elapsed between each transaction and the first transaction.
- `Amount`: Transaction amount.
- `V1–V28`: Anonymized PCA-transformed transaction features.
- `Class`: Binary fraud indicator.

The dataset exhibits significant class imbalance, making conventional accuracy-based evaluation inadequate.

## 4. Technical Methodology

### A. Exploratory Data Analysis & Data Preparation

- Examined transaction distributions, missing values, duplicate observations, and class imbalance.
- Analyzed differences in transaction amounts and temporal patterns between fraudulent and legitimate transactions.
- Identified challenges associated with highly imbalanced fraud classification.

### B. Feature Engineering

Developed additional transaction-level features to improve predictive discrimination:

- **Hour of Day:** Extracted transaction timing information.
- **Cyclical Time Encoding:** Applied sine and cosine transformations to capture periodic transaction behaviour.
- **Log Transaction Amount:** Reduced skewness in transaction amount distribution.
- **Zero-Amount Indicator:** Captured transactions with zero monetary value.

The framework also outlines production-oriented feature engineering opportunities, including card velocity, device activity, transaction amount deviations, merchant risk, and geographical inconsistencies.

### C. Model Development

Developed and compared three machine learning classification models:

| Model | Purpose |
|---|---|
| Logistic Regression | Interpretable baseline model |
| Random Forest | Captures nonlinear relationships and feature interactions |
| XGBoost | Gradient boosting-based fraud risk classification |

Class imbalance was addressed through class weighting, including `scale_pos_weight` in XGBoost.

A chronological train-validation-test split was implemented to reduce temporal leakage and simulate a more realistic transaction scoring environment.

### D. Model Evaluation

Evaluated model performance using metrics particularly relevant to imbalanced fraud detection:

- **ROC-AUC:** Measures the model's ability to distinguish fraudulent and legitimate transactions.
- **PR-AUC:** Evaluates precision-recall trade-offs under severe class imbalance.
- **Precision:** Measures the proportion of flagged transactions that are actually fraudulent.
- **Recall:** Measures the proportion of fraudulent transactions successfully identified.
- **F1-Score:** Balances precision and recall.
- **Brier Score:** Evaluates probabilistic prediction quality.

Precision-recall analysis was prioritized alongside ROC-AUC to ensure that model evaluation reflects the operational challenges of fraud detection.

### E. Cost-Sensitive Decision Optimization

A key component of this project is converting fraud probabilities into actionable business decisions.

Developed a three-tier transaction decisioning framework:

| Risk Category | Recommended Action |
|---|---|
| Low Risk | Approve |
| Medium Risk | Manual Review |
| High Risk | Decline |

Optimized separate review and decline thresholds using an illustrative economic cost framework incorporating:

- Expected fraud losses from approved fraudulent transactions.
- Opportunity and customer-friction costs associated with declining legitimate transactions.
- Operational costs associated with manual transaction reviews.

Additionally, incorporated a manual review capacity constraint to evaluate the relationship between operational resources and fraud capture.

### F. Model Explainability

Implemented model interpretation techniques to understand the drivers of fraud risk.

- Extracted feature importance from the XGBoost model.
- Incorporated SHAP-based explainability to understand feature contributions to individual predictions.
- Identified influential transaction characteristics associated with elevated fraud probabilities.

This supports model transparency, analyst investigation, and more informed decision-making.

### G. Operational Analytics & Monitoring

Extended the modelling framework beyond prediction through:

- Prioritization of high-risk transactions for manual investigation.
- Fraud capture analysis across different review capacities.
- Transaction-level risk segmentation.
- Amount-based and time-based performance analysis.
- Population Stability Index (PSI) to identify potential feature distribution drift.
- Production monitoring recommendations covering data quality, model performance, and business outcomes.

## 5. Technology Stack

| Category | Tools & Technologies |
|---|---|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Statistical Analysis | Statistical Metrics, Classification Analysis |
| Explainable AI | SHAP |
| Visualization | Matplotlib, Seaborn |
| Database | SQL |
| Development Environment | Google Colab |

## 6. Key Business Insights & Expected Deliverables

The framework generates the following analytical outputs:

1. Comparative performance assessment of Logistic Regression, Random Forest, and XGBoost.
2. Fraud probability scores for individual transactions.
3. Optimized approval, review, and decline thresholds.
4. Fraud capture and precision analysis at different manual review capacities.
5. A prioritized manual investigation queue.
6. Feature importance and SHAP-based model interpretation.
7. Segment-level fraud risk analysis.
8. Model drift monitoring using PSI.

**Business Value:** The framework demonstrates how machine learning models can be translated into operational fraud decisioning systems, helping financial institutions balance fraud prevention, customer experience, and operational costs.

*All economic costs used in the decision optimization framework are illustrative assumptions and should be calibrated using actual business data.*

## 7. Repository Structure

```text
Credit-Card-Fraud-Detection/
│
├── Accertify_Fraud_Decision_Sciences_Project.ipynb
│
└── README.md
```

## 8. How to Run the Project

The project is developed in Google Colab and does not require a local Python environment.

1. Clone or download this repository.
2. Open the `.ipynb` notebook in Google Colab.
3. Install the required dependencies using the setup cell.
4. Load the European Credit Card Fraud Detection dataset.
5. Execute the notebook sequentially.
6. Review model performance, optimized decision thresholds, and business analytics outputs.

## 9. Future Enhancements

The current implementation provides a foundation for a more comprehensive production-grade fraud detection platform.

Potential enhancements include:

- **Transaction Velocity Modelling:** Incorporate rolling transaction counts and monetary aggregates across different time windows.
- **Device & Network Intelligence:** Integrate device fingerprinting, IP addresses, geolocation, and linked-account information.
- **Advanced Machine Learning:** Explore LightGBM, CatBoost, Isolation Forest, and neural network-based fraud detection.
- **Unsupervised Anomaly Detection:** Identify emerging fraud patterns that may not be represented in historical labelled data.
- **Real-Time Scoring:** Develop an API-based transaction scoring and decisioning pipeline.
- **Model Monitoring:** Implement automated drift detection, performance tracking, and champion-challenger evaluation.

## 10. Conclusion

This project demonstrates an integrated approach to fraud analytics, combining predictive modelling, statistical evaluation, feature engineering, explainable AI, and cost-sensitive decision optimization.

Rather than treating fraud detection as an isolated classification problem, the framework approaches it as a **business decision science problem**, where the effectiveness of a model is ultimately determined by its ability to improve fraud prevention, optimize operational decisions, and protect legitimate customer transactions.

---

**Author:** Lakshya Rana  
**Domain:** Fraud Analytics | Credit Risk | Machine Learning | Decision Science  
**Environment:** Google Colab
