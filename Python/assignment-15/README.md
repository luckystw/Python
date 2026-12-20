# Assignment 15 — Machine Learning Models and Evaluation

This assignment introduces supervised machine learning with scikit-learn on a college placement dataset (`college.csv`). It covers regression and classification models, evaluation metrics, and the concepts of overfitting, underfitting, bias, and variance.

## 📁 Folder Structure

```text
assignment-15/
├── college.csv
├── task-01/
│   └── linear-regression.ipynb
├── task-02/
│   └── logistic-regression.ipynb
├── task-03/
│   └── naive-bayes-classifier.ipynb
├── task-04/
│   └── knn.ipynb
├── task-05/
│   └── regression-eval-metrics.ipynb
├── task-06/
│   └── classification-eval-metrics.ipynb
├── task-07/
│   └── overfitting-and-underfitting.ipynb
├── task-08/
│   └── bias-and-variance.ipynb
└── README.md
```

## 📋 Tasks

| Task | Topic | Details |
|------|-------|---------|
| Task 01 | Linear Regression | Predict `cgpa` from `age` and `placed`; actual vs predicted plot |
| Task 02 | Logistic Regression | Predict `placed` from `age` and `cgpa` |
| Task 03 | Naive Bayes Classifier | `GaussianNB` compared with Logistic Regression by accuracy |
| Task 04 | K-Nearest Neighbors | Try `k` = 1, 3, 5, 7, 9, 11 and pick the best `k` |
| Task 05 | Regression Evaluation Metrics | MAE, MSE, RMSE |
| Task 06 | Classification Evaluation Metrics | Accuracy, precision, recall, F1-score, classification report, confusion matrix for Logistic Regression, Naive Bayes, and KNN |
| Task 07 | Overfitting and Underfitting | Shallow vs fully grown decision tree, train vs test accuracy |
| Task 08 | Bias and Variance | Conceptual: bias, variance, trade-off, and ways to reduce overfitting |

## 🛠️ Setup

```bash
pip install jupyter numpy pandas matplotlib scikit-learn
jupyter notebook
```

## ▶️ Run

Open the task notebooks in order and run all cells. Each notebook loads `college.csv` from this folder, so update the `pd.read_csv(...)` path (for example `../college.csv`) before running.
