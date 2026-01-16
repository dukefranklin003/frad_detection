Fraud Transaction Detection (Machine Learning)
Project Summary

This project implements a machine learning solution to identify fraudulent financial transactions from a very large and highly imbalanced dataset. The objective is to detect fraud cases reliably and convert model predictions into practical actions that can support real-world fraud prevention systems.

Problem Description

In financial systems, fraudulent transactions occur very rarely but cause significant losses. A major challenge is building a model that does not miss fraud cases, even if it means generating additional alerts for review. This project focuses on prioritizing fraud detection rather than overall accuracy.

Dataset Details

Total records: 6.3+ million transactions

Total features: 11

Target variable: isFraud

Fraud percentage: approximately 0.13%

The dataset is extremely imbalanced, which strongly influences model choice and evaluation strategy.

Methodology

The project follows a structured machine learning workflow:

Data loading and inspection

Removal of non-informative identifier columns

One-hot encoding of categorical variables

Stratified train-test split to preserve fraud ratio

Feature scaling using standardization

Model training using Logistic Regression with class balancing

Probability threshold tuning to improve fraud detection

Evaluation using ROC-AUC, precision, recall, and F1-score

Model Choice

Logistic Regression was selected due to:

High scalability on large datasets

Interpretability

Strong performance when combined with class weighting and threshold tuning

The model was configured to favor recall, ensuring fraudulent transactions are not missed.

Results

ROC-AUC score close to 0.99

Fraud recall achieved: 100%

The model successfully identifies all fraud cases in the test data

Although precision for fraud is low, this trade-off is acceptable in fraud detection scenarios where missing fraud is far more costly.

Practical Use Case

The model is designed to act as a risk-scoring system, not a final decision-maker:

Risk Level	Recommended Action
High risk	Block or manual review
Medium risk	Manual verification
Low risk	Automatic approval

This mirrors how fraud detection systems operate in real financial environments.

Tools & Technologies

Python

Pandas & NumPy

Scikit-learn

Jupyter Notebook
