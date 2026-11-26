# Activity 1 – Multiple Linear Regression

**Course:** Regression and Classification Algorithms (CIE 2) · T.Y. B.Tech AI & DS · Semester V · 2026–27  
**Student:** MADHURA JAGTAP  
**Roll No.:** AD3172  
**Division:** A  
**GitHub Repository:** https://github.com/Madhura108/RCA-CIE2-Activity-1-AD3172

## What this activity is about

This activity explores how multiple factors influence a continuous outcome using Multiple Linear Regression. It includes manual calculations using normal equations, verification using Python libraries, model comparison, coefficient interpretation, assumption checking and evaluation on unseen data.

## Problem framing

The objective is to understand how baseline measurements can explain diabetes disease progression after one year. The model is intended for academic analysis and not for diagnosis or treatment decisions.

## Dataset

- **Name:** Diabetes dataset
- **Source:** Efron, Hastie, Johnstone & Tibshirani (2004), *Least Angle Regression*, Annals of Statistics.
- **Obtained using:** `sklearn.datasets.load_diabetes(scaled=False)`
- **Size:** 442 rows and 11 columns in the original CSV.
- **Features:** age, bmi, bp, s1, s2, s3, s4, s5 and s6.
- **Target:** Disease progression index after one year.
- **Excluded:** sex.

## Work completed

1. Data framing, dictionary and quality checks.
2. Exploratory Data Analysis and correlation analysis.
3. Manual multiple linear regression calculations using normal equations.
4. Comparison of baseline, single-feature and multiple-feature models.
5. Coefficient interpretation.
6. Model evaluation using MAE, MSE, RMSE, R² and adjusted R².
7. Residual diagnostics, VIF and assumption checks.
8. New prediction, conclusion, limitations and ethics.

## Key results

| Model | MAE | RMSE | R² | Adjusted R² |
|---|---:|---:|---:|---:|
| Mean baseline | 64.0 | 73.2 | -0.012 | -0.012 |
| Single feature (BMI) | 52.3 | 63.7 | 0.233 | 0.225 |
| Multiple regression (9 features) | 44.3 | 54.7 | 0.436 | 0.372 |
| VIF-pruned model (7 features) | 44.0 | 54.3 | 0.443 | 0.395 |

The VIF-pruned model explains approximately 44% of the variation in disease progression on the test set.

## Figures

### Scatter plots
![Scatter plots](01_scatter_target_vs_features.png)

### Correlation heatmap
![Correlation heatmap](02_correlation_heatmap.png)

### Residual diagnostics
![Residual diagnostics](03_residual_diagnostics.png)

## Repository structure

```text
├── Activity1_Multiple_Linear_Regression.ipynb
├── diabetes.csv
├── manual_worksheet.md
├── 01_scatter_target_vs_features.png
├── 02_correlation_heatmap.png
├── 03_residual_diagnostics.png
├── README.md
├── requirements.txt
└── .gitignore
```

## How to run

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook Activity1_Multiple_Linear_Regression.ipynb
```

Open the notebook and run the cells.

## Limitations and ethics

This project uses anonymised public research data for educational purposes. The model should not be used to diagnose individuals, make treatment decisions or deny care. Predictions are estimates and are not guarantees.

## Conclusion

The activity demonstrates the implementation and evaluation of Multiple Linear Regression, including manual calculations, model comparison, coefficient interpretation and diagnostic analysis.