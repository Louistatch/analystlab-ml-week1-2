# AnalystLab Africa — Machine Learning Internship
## Week 1–2: Data Preprocessing & Exploratory Data Analysis (EDA)

This repository contains my Week 1–2 submission for the AnalystLab Africa Machine Learning Internship Program, covering data preprocessing and exploratory data analysis (EDA) on two classic datasets: **Titanic** (passenger survival) and **Iris** (flower species classification).

## 📁 Repository Structure

```
├── data/
│   ├── titanic_raw.csv        # Raw Titanic dataset (Kaggle: yasserh/titanic-dataset)
│   ├── iris_raw.csv           # Raw Iris dataset (Kaggle: uciml/iris)
│   ├── titanic_cleaned.csv    # Cleaned, encoded & scaled Titanic dataset
│   └── iris_cleaned.csv       # Cleaned, encoded & scaled Iris dataset
├── notebooks/
│   └── AnalystLab_Week1_2_Preprocessing_EDA.ipynb   # Full analysis notebook
├── plots/                     # All generated visualizations (PNG)
├── reports/
│   └── AnalystLab_Week1_2_Summary_Report.docx        # Written summary report
└── README.md
```

## 🎯 Objective

Prepare both datasets for machine learning by handling missing values, duplicates, and outliers, encoding categorical variables, scaling numerical features, and exploring feature relationships through visualization and correlation analysis.

## 🔧 Techniques Used

- **Missing value treatment:** median/mode imputation, binary indicator features
- **Duplicate removal**
- **Outlier detection & treatment:** IQR method
- **Encoding:** Label Encoding, One-Hot Encoding
- **Feature scaling:** StandardScaler
- **EDA:** univariate & bivariate analysis, correlation heatmaps
- **Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## 💡 Key Findings

**Titanic** — Gender (corr. -0.54) and passenger class (corr. -0.34) are the strongest predictors of survival: ~74% of women survived vs. ~19% of men.

**Iris** — Petal width (corr. 0.96) and petal length (corr. 0.95) almost perfectly separate the three species; sepal measurements alone are much noisier separators.

## 👤 Author

TATCHIDA Issodo Louis
Machine Learning Intern, AnalystLab Africa

## 📌 Program

Part of the [AnalystLab Africa](https://www.linkedin.com/) Machine Learning Internship Program — Week 1–2 Assignment.
