# Credit Risk Prediction System

A Streamlit machine learning application that predicts the likely loan approval outcome for an applicant using historical loan application data.

## Live Application

[Open the Credit Risk Prediction App](https://credit-risk-prediction-mzu2vhibmwvcemgdgxvpra.streamlit.app/)

## Project Overview

The Credit Risk Prediction System helps demonstrate how applicant, demographic and financial information can be used to estimate whether a loan application is likely to be approved or not approved.

The application loads a trained classification model and provides a simple interface where users enter applicant details and receive an immediate prediction.

> This application predicts patterns associated with historical loan approval decisions. It does not determine a borrower's actual creditworthiness or guarantee a real lending outcome.

## Features

- Interactive applicant information form
- Personal and financial information inputs
- Machine learning-based loan eligibility prediction
- Clear approved or not-approved result display
- Informational notice explaining that the prediction is experimental
- Deployed as an accessible Streamlit web application

## Applicant Information

### Personal Information

- Gender: Male or Female
- Marital status: Married or Not Married
- Number of dependents: 0, 1, 2 or 3
- Education: Graduate or Not Graduate
- Employment status: Self-employed or Not Self-employed
- Property area: Urban, Semiurban or Rural

### Financial Information

- Applicant income
- Co-applicant income
- Loan amount
- Loan term in months
- Credit history: Yes or No

## Prediction Output

After submitting the form, the application displays one of two possible outcomes:

- **Loan Approved** — the model predicts approval based on historical patterns.
- **Loan Not Approved** — the model predicts rejection based on historical patterns.

The result is intended for educational and demonstration purposes and is not an actual lending decision.

## Machine Learning Models

Three classification algorithms were evaluated:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

Logistic Regression was selected as the final model based on its evaluation performance.

## Model Evaluation

The models were evaluated on a held-out test set containing 123 records.

| Model | Accuracy | Approval Precision | Approval Recall | Approval F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 86.18% | 84.00% | 98.82% | 90.81% |
| Decision Tree | 73.98% | 81.93% | 80.00% | 80.95% |
| Random Forest | 81.30% | 83.70% | 90.59% | 87.01% |

Logistic Regression achieved the highest accuracy and approval-class F1-score, so it was used for deployment.

## Project Methodology

1. Collected and loaded loan application data.
2. Explored the dataset and variable distributions.
3. Cleaned and preprocessed applicant information.
4. Applied feature engineering and encoding techniques.
5. Trained Logistic Regression, Decision Tree and Random Forest models.
6. Compared model performance using accuracy, precision, recall, F1-score and confusion matrices.
7. Selected Logistic Regression as the final model.
8. Saved the trained model and deployed it with Streamlit.

## Technologies Used

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Joblib
- Matplotlib
- Seaborn
- Jupyter Notebook

## Repository Structure

```text
credit-risk-prediction/
├── app.py
├── models/
│   └── loan_eligibility_model.pkl
├── notebooks/
│   └── Loan_Eligibility_Credit_Risk_Prediction.ipynb
├── requirements.txt
└── README.md
```

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/Zoey236/credit-risk-prediction.git
cd credit-risk-prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Start the application

```bash
streamlit run app.py
```

## Limitations

- The model learns from historical loan approval outcomes rather than actual borrower repayment or default behaviour.
- It is not an actual credit scoring system and should not be used as a definitive lending decision tool.
- Predictions may reflect limitations or biases in the original dataset.
- The dataset does not provide sufficient evidence of future loan repayment or default risk.

## Future Improvements

- Use datasets containing actual repayment and default outcomes
- Compare additional machine learning algorithms
- Tune classification thresholds for different business requirements
- Add prediction probabilities and explainable AI explanations
- Include model and fairness monitoring
- Improve the interface and accessibility
- Add data validation and stronger error handling

## Conclusion

This project demonstrates an end-to-end supervised machine learning workflow, including data exploration, preprocessing, model comparison, evaluation and Streamlit deployment. It provides an accessible interface for estimating loan approval patterns from applicant information.

**Project Type:** Machine Learning / Supervised Classification  
**Application Framework:** Streamlit  
**Status:** Completed and Deployed
