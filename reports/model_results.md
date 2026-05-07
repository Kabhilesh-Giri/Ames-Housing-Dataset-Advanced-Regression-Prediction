# Model Results

This report summarizes the holdout results from the notebook in `notebooks/ames_housing_price_prediction.ipynb`.

## Final Recommendation

Gradient Boosting produced the best holdout performance:

| Metric | Value |
| --- | ---: |
| RMSE | USD 26,752.61 |
| MAE | USD 15,850.26 |
| R2 | 0.9067 |
| Best parameters | `learning_rate=0.05`, `max_depth=3`, `min_samples_leaf=1`, `n_estimators=300` |

## Model Comparison

| Rank | Model | Family | CV RMSE | Train RMSE | Test RMSE | Test MAE | Test R2 |
| ---: | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | GradientBoosting | Tree-based | 29,311.31 | 11,433.48 | 26,752.61 | 15,850.26 | 0.9067 |
| 2 | Polynomial ElasticNet | Linear / polynomial | 31,887.09 | 17,232.86 | 27,239.12 | 16,671.04 | 0.9033 |
| 3 | Baseline Linear Regression | Linear | - | 20,694.61 | 29,177.40 | 19,755.97 | 0.8890 |
| 4 | RandomForest | Tree-based | 29,403.57 | 10,878.44 | 29,295.53 | 17,472.39 | 0.8881 |
| 5 | Lasso | Regularized linear | 33,500.11 | 26,245.95 | 31,157.15 | 18,453.05 | 0.8734 |
| 6 | Ridge | Regularized linear | 33,498.80 | 26,195.66 | 31,429.96 | 18,911.19 | 0.8712 |
| 7 | ElasticNet | Regularized linear | 33,494.01 | 26,909.77 | 31,828.87 | 18,781.78 | 0.8679 |
| 8 | DecisionTree | Tree-based | 38,819.49 | 20,708.41 | 37,043.70 | 22,865.09 | 0.8211 |

## Top Feature Importances

Feature importances are from the best Gradient Boosting model.

| Feature | Importance | Correlation with SalePrice | Direction Hint |
| --- | ---: | ---: | --- |
| `TotalSF` | 0.3689 | 0.7656 | Often associated with higher prices |
| `OverallQual` | 0.3123 | 0.7856 | Often associated with higher prices |
| `TotalFinishedSF` | 0.0657 | 0.6831 | Often associated with higher prices |
| `2ndFlrSF` | 0.0214 | 0.3140 | Often associated with higher prices |
| `GarageCars` | 0.0209 | 0.6463 | Often associated with higher prices |
| `BsmtQual` | 0.0209 | 0.5896 | Often associated with higher prices |
| `YearBuilt` | 0.0202 | 0.5165 | Often associated with higher prices |
| `KitchenQual` | 0.0148 | 0.6607 | Often associated with higher prices |
| `LotArea` | 0.0137 | 0.2662 | Often associated with higher prices |
| `HouseAge` | 0.0134 | -0.5164 | Often associated with lower prices |

## Interpretation

The tuned Gradient Boosting model captured nonlinear relationships and feature interactions more effectively than the baseline linear models. The Polynomial ElasticNet model was a close second, showing that nonlinear feature expansion helped, but the tree ensemble achieved the best overall balance of RMSE, MAE, and R2 on the holdout split.
