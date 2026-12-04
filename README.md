Task 03: Train and Evaluate Baseline Models

1. Project Overview

This project trains and evaluates baseline machine learning models for a simulated customer churn dataset.

2. Dataset

Input file: "practice-data.csv"

The dataset contains:

- "customer_id"
- "tenure_months"
- "monthly_charge"
- "tickets"
- "contract"
- "churn"

3. Tools and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

4. Models

1. Logistic Regression
2. Majority Baseline using "DummyClassifier"

5. Results

Model| Accuracy
Logistic Regression| 43.75%
Majority Baseline| 78.125%

Logistic Regression performed worse than the majority baseline on the test dataset.

6. Validation

Three validation cases were tested:

1. Normal Input: Predictions were generated for all 32 test records.
2. Missing Input: The model raised a "ValueError" because Logistic Regression does not directly accept missing values.
3. Invalid Input: Negative tenure was rejected using input validation.

7. Assumptions and Limitations

- The dataset represents a simulated customer churn scenario.
- Model performance is limited by the available data and current preprocessing.
- Missing values require preprocessing before prediction.
- Logistic Regression performed worse than the majority baseline.