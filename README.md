
# Fraud & Scam SMS Detection (AI/ML)

A complete, runnable project to detect spam/fraud SMS using a TF‑IDF + Logistic Regression pipeline.

## Features
- Clean Flask web app with an attractive Bootstrap UI
- Trainable ML pipeline (TF‑IDF + Logistic Regression)
- Synthetic dataset (~800 rows) included at `data/sms_dataset.csv`
- Saved model at `models/sms_model.joblib`
- Charts: class distribution and confusion matrix (`static/`)

## Quick Start

```bash
# 1) Create and activate a virtual environment (optional but recommended)
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

# 2) Install dependencies
pip install -r requirements.txt

# 3) (Optional) Retrain the model
python train_model.py

# 4) Run the app
python app.py
# Visit http://127.0.0.1:5000
```

## Tech
- Python 3.9+
- scikit-learn, pandas, Flask
- TF-IDF for text representation
- Logistic Regression classifier

## Current Model Snapshot
- Test accuracy during packaging: **1.0000**

You can replace `data/sms_dataset.csv` with your own labeled data (columns: `text`, `label` where label ∈ {ham, spam}) and rerun `train_model.py`.
