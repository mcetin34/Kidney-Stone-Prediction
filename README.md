# Project 05 — Kidney Stone Prediction

An educational binary classification comparison on synthetic urine analysis data.

## Competition and data

- [Competition](https://www.kaggle.com/competitions/playground-series-s3e12)
- [Data](https://www.kaggle.com/competitions/playground-series-s3e12/data)
- [Rules](https://www.kaggle.com/competitions/playground-series-s3e12/rules)
- Dataset card license: CC BY 4.0; competition rules also apply.
- 414 labeled records, 276 competition test records, six numeric predictors.
- Target: `target`; evaluation metric: ROC-AUC.

## Workflow

EDA, class distribution and correlation analysis, 80/20 stratified holdout, nine classifiers, StandardScaler pipelines for scale-sensitive models, model comparison, full-data refit and probability prediction.

## Validation results

Selected model: XGBoost. XGBoost and Random Forest tied on ROC-AUC to the reported precision; XGBoost had higher recall and F1 than Random Forest on this split.

| Metric | Value |
|---|---:|
| Accuracy | 0.710843 |
| Precision | 0.658537 |
| Recall | 0.729730 |
| F1 Score | 0.692308 |
| ROC-AUC | 0.813161 |

These metrics were recorded in the original notebook run. The submission file was prepared; Kaggle evaluation scores are unavailable.

## Run

1. Download `train.csv` and `test.csv` from the competition after accepting the applicable rules.
2. Locally, put the CSV files next to the notebook and run `pip install -r requirements.txt`. On Kaggle, attach the competition data.
3. Open [Kidney_Stone_Prediction_EN.ipynb](Kidney_Stone_Prediction_EN.ipynb) and run all cells.

Notebook outputs are cleared in the distributed copy. Raw data, submissions and model weights are not included. The repository MIT license covers original code and documentation, not third-party data.

## Intended use

Educational work using a small synthetic dataset. Not clinically validated; not intended for medical diagnosis.
