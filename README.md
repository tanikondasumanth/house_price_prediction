# house_price_prediction

# House Price Prediction (California Housing) — VS Code Starter

A clean, beginner‑friendly ML project that predicts median house prices using the **California Housing** dataset from scikit‑learn.

## What’s inside
- Reproducible **sklearn Pipeline + GridSearchCV**
- Baselines (Linear/Ridge) + **RandomForest** model
- Clean project layout, VS Code settings, and CLI scripts
- Metrics: **MAE, RMSE, R²** and residual plot

## Quickstart
```bash
# 1) Create & activate a virtual environment
python -m venv .venv
# Windows
.\.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

# 2) Install packages
pip install -r requirements.txt

# 3) Train (does CV + saves best model to models/model.joblib)
python -m src.train

# 4) Evaluate on the held‑out test set
python -m src.evaluate

# 5) Predict from CLI (numbers are examples)
python -m src.predict --MedInc 3.5 --HouseAge 20 --AveRooms 5.2 --AveBedrms 1.1 --Population 800 --AveOccup 3.0 --Latitude 34.2 --Longitude -118.4
```

Open this folder in **VS Code**, select the `.venv` interpreter, and you’re set.
