# Nifty 250 ML Stock Selection

An end-to-end machine learning pipeline for quantitative stock selection on the **Nifty 250** Indian equity universe — covering target definition, feature engineering, feature selection, model training, backtesting, and ensemble construction.

## Overview

This project builds a systematic stock-picking pipeline that:

1. Defines forward-looking return targets (absolute and relative-to-index)
2. Engineers and selects predictive features from OHLCV, fundamental, and analyst estimate data
3. Trains XGBoost classifiers with hyperparameter optimization (Hyperopt)
4. Backtests model predictions over non-overlapping holding windows
5. Constructs a final multi-model ensemble based on out-of-sample performance

## Pipeline Workflow

```
Data Preprocessing → Feature Selection → Model Training → Prediction → Evaluation → Backtesting → Ensemble
```

### 1. Data Preprocessing
Builds target variables and train/val/test/holdout splits from raw Bloomberg equity data.
- **Old targets**: simple absolute 14-day forward return (>3.5% / >4.5%)
- **New targets ("combo")**: absolute 14-day return **and** relative outperformance vs. the Nifty 250 index

### 2. Feature Selection
A three-stage filter cascade narrows the raw feature set:

`ANOVA + Chi²` → `Mutual Information` → `Boruta`

Producing four feature set variants: `anova_chi2`, `boruta`, `combined`, `new_anova`.

### 3. Model Training
XGBoost models trained per feature set, with **Hyperopt (TPE)** search across 9 hyperparameters, evaluated against 13 validation metrics — 156 models in total.

### 4. Prediction
Trained models generate stock-level predictions, exported as Excel per feature set. Predictions across all feature sets are also merged into `final_combined/`, split by threshold (`3_5t` / `4_5t`) and by `val` / `test` / `holdout`.

### 5. Evaluation
Per-feature-set model comparison reports summarizing validation performance.

### 6. Backtesting
Non-overlapping 14-day holding windows, close-to-close pricing, top-10 stocks selected per date per model. Key metrics: average basket return, average index return, average excess return, win ratio, beat ratio.

### 7. Ensemble Construction
Final model selected by combining 2–5 models (from an 18-model shortlist) filtered on win ratio and return criteria across validation, test, and holdout sets — producing a single winning 5-model ensemble.

## Repository Structure

```
model/
├── code/
│   ├── backtesting/           # Ensemble backtesting notebook + result exports
│   ├── data preprocessing/    # Target construction and train/val/test/holdout splits
│   ├── feature selection/     # ANOVA+Chi², Boruta, combined, and new-target feature selection
│   └── model training/        # XGBoost + Hyperopt training per feature set
│
├── features/                  # Selected feature sets per method
├── trained_models/            # Serialized trained models per feature set
├── prediction/                # Model predictions per feature set, plus final combined predictions
└── evaluation/                # Model comparison results per feature set
```

<details>
<summary>Full directory tree</summary>

```
model/
├── code/
│   ├── backtesting/
│   │   ├── final_ensemble.ipynb
│   │   └── result/
│   │       ├── backtest_results_final.xlsx
│   │       ├── basket_details_final_val.xlsx
│   │       ├── basket_details_final_test.xlsx
│   │       ├── basket_details_final_holdout.xlsx
│   │       ├── crosscheck_comparison_final.xlsx
│   │       ├── single_model_performance.csv
│   │       └── top_combo_model_performance.csv
│   │
│   ├── data preprocessing/
│   │   ├── old_target_preprocessing.ipynb
│   │   ├── new_target_preprocessing.ipynb
│   │   └── split/
│   │       ├── old/
│   │       └── new/
│   │
│   ├── feature selection/
│   │   ├── anova_chi2.ipynb
│   │   ├── boruta.ipynb
│   │   ├── combined.ipynb
│   │   └── new_anova.ipynb
│   │
│   └── model training/
│       ├── anova_chi2.ipynb
│       ├── boruta.ipynb
│       ├── combined.ipynb
│       └── new_anova.ipynb
│
├── features/
│   ├── anova_chi2/
│   ├── boruta/
│   ├── combined/
│   └── new_anova/
│
├── trained_models/
│   ├── anova_chi2/
│   ├── boruta/
│   ├── combined/
│   └── new_anova/
│
├── prediction/
│   ├── anova_chi2/
│   │   └── excel/
│   │
│   ├── boruta/
│   │   └── excel/
│   │
│   ├── combined/
│   │   └── excel/
│   │
│   ├── new_anova/
│   │   └── excel/
│   │
│   └── final_combined/
│       ├── COMBINED_ALL_3_5t_val.xlsx
│       ├── COMBINED_ALL_3_5t_test.xlsx
│       ├── COMBINED_ALL_3_5t_holdout.xlsx
│       ├── COMBINED_ALL_4_5t_val.xlsx
│       ├── COMBINED_ALL_4_5t_test.xlsx
│       └── COMBINED_ALL_4_5t_holdout.xlsx
│
└── evaluation/
    ├── anova_chi2/
    │   └── model_comparison_results_anova_chi2.csv
    │
    ├── boruta/
    │   └── model_comparison_results_boruta.csv
    │
    ├── combined/
    │   └── model_comparison_results_combined.csv
    │
    └── new_anova/
        └── model_comparison_results_new_anova.csv
```

</details>

## Feature Sets

| Feature Set   | Selection Method                        |
|---------------|------------------------------------------|
| `anova_chi2`  | ANOVA F-test + Chi² filter               |
| `boruta`      | Boruta wrapper method                    |
| `combined`    | ANOVA+Chi² → Mutual Information → Boruta |
| `new_anova`   | Combo-target variant of ANOVA+Chi²       |

## Requirements

- Python 3.x
- `xgboost`
- `hyperopt`
- `boruta`
- `scikit-learn`
- `pandas`, `numpy`
- `openpyxl` (Excel I/O)

Install with:
```bash
pip install xgboost hyperopt boruta scikit-learn pandas numpy openpyxl
```

## Usage

Run notebooks in order for a given feature set:

1. `code/data preprocessing/` — build targets and splits
2. `code/feature selection/` — select features
3. `code/model training/` — train and tune models
4. Generate predictions and evaluation reports
5. `code/backtesting/final_ensemble.ipynb` — backtest and build the final ensemble

## Outputs

- **Backtest results**: `code/backtesting/result/backtest_results_final.xlsx`
- **Basket-level detail**: per-split Excel files (`val`, `test`, `holdout`)
- **Model performance**: `single_model_performance.csv`, `top_combo_model_performance.csv`
- **Cross-validation checks**: `crosscheck_comparison_final.xlsx`
