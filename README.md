# Ames Housing Price Prediction

![Python](https://img.shields.io/badge/Python-3.11-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-regression-orange)
![Status](https://img.shields.io/badge/status-portfolio--ready-brightgreen)

Supervised machine learning project for predicting residential sale prices in Ames, Iowa. The work compares linear, regularized, polynomial, and tree-based regression models with leakage-free preprocessing and holdout evaluation.

## Results at a Glance

| Best model | Holdout RMSE | Holdout MAE | Holdout R2 |
| --- | ---: | ---: | ---: |
| Gradient Boosting Regressor | USD 26,752.61 | USD 15,850.26 | 0.9067 |

The final Gradient Boosting model delivered the strongest holdout performance, lowering RMSE by about USD 2,425 versus the baseline linear regression model.

![Model comparison](reports/figures/model_comparison.svg)

## What This Project Shows

- Built a full supervised regression workflow for housing price prediction.
- Performed EDA on 1,460 training records and 79 property features.
- Handled missing values with domain-aware imputations, including neighborhood-level lot frontage filling.
- Encoded ordinal and nominal categorical features separately.
- Applied robust scaling, discretization, and engineered predictors such as `TotalSF`, `TotalBath`, `HouseAge`, `RemodelAge`, and `TotalFinishedSF`.
- Compared Linear Regression, Ridge, Lasso, Elastic Net, Polynomial Elastic Net, Decision Tree, Random Forest, and Gradient Boosting models.
- Tuned regularized and tree-based models with cross-validation.

## Key Predictors

The best model relied most on total square footage, overall material/finish quality, finished living area, garage capacity, basement quality, year built, and kitchen quality.

![Feature importance](reports/figures/feature_importance.svg)

## Repository Structure

```text
.
|-- data/
|   |-- train.csv
|   |-- test.csv
|   |-- sample_submission.csv
|   `-- data_description.txt
|-- notebooks/
|   `-- ames_housing_price_prediction.ipynb
|-- reports/
|   |-- figures/
|   |   |-- model_comparison.svg
|   |   `-- feature_importance.svg
|   `-- model_results.md
|-- .gitignore
|-- README.md
`-- requirements.txt
```

## How to Run

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Open `notebooks/ames_housing_price_prediction.ipynb` and run the cells from top to bottom. The notebook includes the full analysis, model training code, evaluation tables, and interpretation.

## Detailed Results

See [reports/model_results.md](reports/model_results.md) for the complete model comparison table and feature-importance summary.
