# Credit Scoring Model

This repository is for **Task 1: Credit Scoring Model** from the CodeAlpha machine learning internship tasks.

## Task 1 Alignment

- **Objective:** Predict an individual's creditworthiness using past financial data.
- **Approach:** Use classification algorithms on structured tabular data.
- **Required evaluation focus:** Precision, Recall, F1-Score, and ROC-AUC.

## Project Overview

The notebook performs an end-to-end workflow:

- Loads the German Credit dataset with `fetch_openml(data_id=31)`.
- Cleans data and encodes categorical variables.
- Splits data into train/test sets and scales features.
- Trains and compares multiple classification models.
- Evaluates models with strong focus on Precision, Recall, F1-score, and ROC-AUC.
- Saves the best model artifact for reuse.

## Models Used

- Logistic Regression
- Random Forest
- XGBoost
- Gradient Boosting

These models satisfy the "classification algorithms" requirement for Task 1.

## Repository Structure

```text
CodeAlpha_Credit-Scoring-Model/
|-- CodeAlpha_CreditScoring.ipynb
|-- requirements.txt
|-- README.md
`-- .gitignore
```

## How To Run

1. Create and activate a Python virtual environment.
2. Install required dependencies:
   - `pip install -r requirements.txt`
3. Launch Jupyter:
   - `jupyter notebook`
4. Open and run `CodeAlpha_CreditScoring.ipynb` from top to bottom.

## Output

The notebook saves the trained best model and scaler to:

- `credit_scoring.pkl`

This file can be loaded later for inference without retraining.
