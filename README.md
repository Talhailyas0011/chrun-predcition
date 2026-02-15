# Churn Prediction (Retention vs Dropout)

Target:
- `retention` (1 = retained, 0 = dropout)

This setup is built for:
- **80/20 train-test split** (strict)
- **Hyperparameter tuning** (Random Forest + CV)
- **Full logging to terminal and file**
- **Saving everything needed for application use**
- **Optional final retrain on 100% data** for production model

Leakage-safe training:
- Drops `dropout.semester` and `student.id`

## Project structure

```text
churn prediction/
├── dataset.xlsx
├── dictionary.xlsx
├── requirements.txt
├── train_churn_model.py
├── predict_churn.py
├── tests/
│   └── test_train_churn_model.py
└── artifacts/
    ├── model_train80.joblib
    ├── model_full_production.joblib
    ├── metrics.json
    ├── training_config.json
    ├── training.log
    ├── feature_importance_train80.csv
    ├── feature_importance_full.csv
    └── test_predictions.csv
```

## Run everything (recommended commands)

### 1) Environment setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2) Unit test

```bash
python -m unittest tests/test_train_churn_model.py
```

### 3) Proper full training (best-quality default)

```bash
python train_churn_model.py --test-size 0.2 --n-iter 40 --cv 5
```

What this command does:
- Splits into **80% train / 20% test**
- Tunes Random Forest on train data using CV
- Finds best decision threshold from train out-of-fold predictions
- Evaluates on untouched 20% test set
- Saves evaluated model (`model_train80.joblib`)
- Retrains best configuration on **100% dataset** and saves production model (`model_full_production.joblib`)
- Writes detailed logs to terminal + `artifacts/training.log`

### 4) Application prediction using saved production model

```bash
python predict_churn.py --model-path artifacts/model_full_production.joblib --input-path dataset.xlsx --sheet-name Sheet1 --output-path artifacts/predictions.csv
```

## Main outputs you should use

- `artifacts/model_full_production.joblib`
  - Use this in your app for real predictions.
- `artifacts/metrics.json`
  - Final metrics, best params, threshold, artifact paths.
- `artifacts/training.log`
  - Full terminal-style training log history.
- `artifacts/test_predictions.csv`
  - Per-row predictions for the 20% test split (for audit/debug).

## Faster run (if you need quick check)

```bash
python train_churn_model.py --test-size 0.2 --n-iter 10 --cv 3
```
