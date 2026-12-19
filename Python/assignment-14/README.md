# Assignment 14 — Feature Engineering and Data Preprocessing

This assignment covers feature engineering and preprocessing techniques for machine learning using Pandas and scikit-learn on a college placement dataset (`college.csv`). It includes creating new features, encoding categorical data, scaling numerical data, and building reusable preprocessing pipelines.

## 📁 Folder Structure

```text
assignment-14/
├── college.csv
├── task-01/
│   └── new-features.ipynb
├── task-02/
│   └── handling-data-and-text-features.ipynb
├── task-03/
│   └── one-hot-encoding.ipynb
├── task-04/
│   └── standardization.ipynb
├── task-05/
│   └── normalisation.ipynb
├── task-06/
│   └── column-transformer.ipynb
├── task-07/
│   └── preprocessing-pipeline.ipynb
└── README.md
```

## 📋 Tasks

| Task | Topic | Techniques Used |
|------|-------|-----------------|
| Task 01 | New Features | `pd.cut` binning (age group, CGPA category), ratio feature, `np.where` flag |
| Task 02 | Handling Data and Text Features | Derived numeric features plus text-length features from `name`, `city`, `profession` |
| Task 03 | One-Hot Encoding | `pd.get_dummies` on categorical columns |
| Task 04 | Standardization | `StandardScaler` on `age` and `cgpa` |
| Task 05 | Normalisation | `MinMaxScaler` vs `StandardScaler` comparison |
| Task 06 | Column Transformer | `ColumnTransformer` with `OneHotEncoder` and passthrough |
| Task 07 | Preprocessing Pipeline | `Pipeline` + `ColumnTransformer` combining scaling and encoding |

## 🛠️ Setup

```bash
pip install jupyter numpy pandas scikit-learn
jupyter notebook
```

## ▶️ Run

Open the task notebooks in order and run all cells. Each notebook loads `college.csv` from this folder, so update the `pd.read_csv(...)` path (for example `../college.csv`) before running.
