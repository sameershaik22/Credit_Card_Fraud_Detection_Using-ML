# Credit Card Fraud Detection — Machine Learning

A notebook-based analysis of transaction data focused on distinguishing legitimate transactions from fraudulent ones.

## Notebook workflow

The notebook currently includes:
- Loading transaction records with pandas.
- Inspecting dataset structure, summary statistics, and missing values.
- Exploring the target class distribution.
- Separating legitimate and fraudulent transactions for comparison.
- Comparing transaction amount statistics across classes.
- Sampling the majority class as part of the class-imbalance workflow.

## Getting started

Place the source file `creditcard.csv` in the notebook's expected working directory, then open `creditcard.ipynb` in Jupyter or Google Colab.

Core dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Repository contents

- `creditcard.ipynb` — exploratory data analysis and preprocessing notebook.
- `creditcard.csv` — expected input dataset (provide it locally if it is not included in the repository).

## Evaluation

Fraud datasets are typically highly imbalanced. Accuracy alone is not sufficient to assess a classifier; use precision, recall, F1-score, and the confusion matrix when evaluating a trained model. Add verified model results here once the experiment is complete.
