# Forecasting Sri Lanka's Apparel Exports to the USA with Machine Learning and SHAP

Final-year data science research project. Four machine-learning models forecast Sri Lanka's monthly apparel exports to the United States 1, 3 and 6 months ahead from macroeconomic indicators, are evaluated by walk-forward validation across the 2022 to 2023 economic crisis and the recovery, and are explained with SHAP to show which drivers matter in each regime.

![Walk-forward forecasts of all models at a one-month horizon](outputs/figures/forecasts_all_models_h1.png)

## Headline findings

- **Every model beats the seasonal naive benchmark at one month ahead**, and the gain is statistically significant for all four (Diebold-Mariano test, p < 0.01). SVR is the most accurate (MASE 0.67 vs 1.06 for the benchmark).
- **Non-linear tree ensembles did not beat the linear model.** ElasticNet matched or outperformed Random Forest and XGBoost at every horizon, so the predictive information lies in the features, not in the non-linear learner. A pre-registered hypothesis was therefore not supported, and the study reports that honestly.
- **Accuracy decays with horizon** for all models, as the direct multi-step design predicts.
- **During the crisis, US clothing retail sales dominated the SHAP attributions**, followed by the oil price. Sri Lankan inflation, expected to be a leading driver, ranked only third to fifth. Random Forest and XGBoost agree on this ranking.
- **Textile import volumes added nothing** as an extra predictor.

## Data

| Item | Detail |
|---|---|
| Target | Monthly apparel and made-up textile exports (HS 61-63) from Sri Lanka to the USA, USD million, as published by the JAAF Data Center |
| Period | January 2010 to May 2026, 197 monthly observations |
| Predictors | LKR/USD exchange rate (CBSL), Sri Lanka CCPI inflation, US clothing retail sales (FRED MRTSSM448USS), US Economic Policy Uncertainty index, Brent oil price, COVID and crisis dummies, lagged exports, calendar month |
| Extension | Sri Lanka textile imports (CBSL) as feature set B |
| Regimes | Stable 2013-2019, COVID 2020-2021, crisis 2022-2023, recovery 2024-2026 |

All source files, the merged master dataset and the modelling dataset are in `Dataset/` with a column guide sheet.

## Method

- **Models:** seasonal naive benchmark, ElasticNet, SVR (RBF kernel), Random Forest, XGBoost. Classical time-series models were out of scope by design; deep learning was excluded because 197 rows is too few.
- **Evaluation:** expanding-window walk-forward forecasting with a monthly refit, first training window 2011 to 2021, 53 test months from January 2022 to May 2026, direct forecasts at horizons 1, 3 and 6. Every predictor is known at the forecast origin. Hyperparameters tuned by time-ordered cross-validation inside the training window only.
- **Metrics:** MASE as the headline, with RMSE, MAE and MAPE. Diebold-Mariano tests with the Harvey-Leybourne-Newbold correction for pairwise comparisons.
- **Explainability:** exact TreeSHAP on XGBoost (primary) and Random Forest (robustness check), aggregated by regime; approximate KernelSHAP on SVR as an exploratory extension.
- **Hypotheses and decision rules were fixed before any model was run** under the final design, and the notebooks compute the verdicts mechanically from the saved tables.

## Results (53 test months, MASE; lower is better, 1.0 equals the seasonal naive)

| Model | h = 1 | h = 3 | h = 6 |
|---|---|---|---|
| Seasonal naive | 1.06 | 1.07 | 1.08 |
| ElasticNet | 0.71 | 0.89 | **0.87** |
| **SVR** | **0.67** | **0.82** | 0.98 |
| Random Forest | 0.74 | 1.02 | 1.08 |
| XGBoost | 0.75 | 0.98 | 1.13 |

Full tables with RMSE, MAE and MAPE, results split by regime, the hypothesis verdicts and all Diebold-Mariano tests are in `outputs/tables/`.

![Mean absolute SHAP of the macro variables by regime](outputs/figures/shap_regime_bars.png)

## Repository layout

```
notebooks/            the full pipeline, numbered in run order
  00_config_and_helpers   shared config, feature builder, walk-forward engine
  01_eda                  descriptive statistics, STL, stationarity, VIF, cross-correlations
  02 to 06                seasonal naive, ElasticNet, SVR, Random Forest, XGBoost + SHAP
  07_model_comparison     metrics tables, Diebold-Mariano tests, hypothesis verdicts
  08_regime_shap          SHAP by regime
  10, 11, diag_*, checks/ exploratory hybrid, SVR KernelSHAP, overfitting diagnostics, checks
Dataset/              modelling and master datasets and the predictor source files
data/                 JAAF export series (target)
outputs/figures       every figure
outputs/tables        every table, including verdicts and statistical tests
outputs/predictions   walk-forward forecasts of every model
outputs/models        fitted models and SHAP values
```

## Reproducing

```
pip install -r requirements.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 01_eda.ipynb
# then 02 ... 08 in order; each starts with %run 00_config_and_helpers.ipynb
```

Seeds are fixed and every fit runs single-threaded, so the results are deterministic. Grid searches reuse the saved tuning tables by default; set `TUNING_REUSE_SAVED = False` in notebook 00 for a from-scratch run (about 45 minutes on a 4-core laptop).

## Tech stack

Python, pandas, scikit-learn, XGBoost, SHAP, statsmodels, SciPy, Matplotlib, Jupyter.

## Author

Kavindu Sachintha, BSc (Hons) Data Science, NIBM. Research project, 2026.

## License

Code is released under the MIT License. The data files are redistributed from their public sources (JAAF, Central Bank of Sri Lanka, FRED, policyuncertainty.com) for reproducibility; please cite those sources directly.
