# Predictive Modeling and Risk Scoring for Bank Customer Churn

## Project overview
This project predicts the probability that a bank customer will exit (`Exited=1`) and provides an interactive Streamlit dashboard.

## Dataset
Place `European_Bank.csv` in `data/`. The supplied dataset has 10,000 rows and 14 columns. The target is `Exited`.

## Setup (Windows)
1. Install Python 3.10 or newer.
2. Open this project folder in VS Code.
3. Open Terminal and run:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

4. Train and compare models:

```bash
python train_model.py
```

5. Launch the dashboard:

```bash
streamlit run app.py
```

## Setup (macOS/Linux)
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python train_model.py
streamlit run app.py
```

## Methodology
- Remove identifier fields (`CustomerId`, `Surname`) and constant `Year`.
- Add engineered ratios/interactions.
- Stratified 80/20 train-test split with fixed random seed.
- One-hot encode `Geography` and `Gender`; impute and scale numeric columns.
- Compare Logistic Regression, Decision Tree, Random Forest, Gradient Boosting.
- Save a Gradient Boosting model and probability threshold of 0.35 as an initial recall/precision trade-off.
- Evaluate accuracy, precision, recall, F1, ROC-AUC, confusion matrix and permutation importance.

## Outputs
Training creates:
- `models/best_model.pkl`
- `outputs/model_comparison.csv`
- `outputs/selected_model_metrics.json`
- `outputs/test_predictions.csv`
- `outputs/feature_importance.csv`
- `outputs/feature_importance.png`
- `outputs/confusion_matrix.png`

## Important limitations
This is an educational prototype, not a production banking decision system. The dataset is historical and synthetic/benchmark-style in structure; confirm its provenance before describing it as real European Central Bank data. A churn probability is not a causal explanation. Review model fairness, calibration, data protection, security, drift, and human oversight before deployment. The threshold must be selected using business costs and validation data.
