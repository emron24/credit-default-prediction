# High-Recall Financial Risk Modeling (Credit Card Default Prediction)

## 📌 Objective
Predict credit card default with **high Recall** to minimize false negatives (missed defaulters).

## 📊 Dataset
- UCI Default of Credit Card Clients (30,000 clients, 23 features).
- Imbalance: 78% non-defaulters, 22% defaulters.

## 🔎 Roadmap
1. EDA → imbalance check, correlation heatmap.
2. Feature Engineering → log transforms, categorical fixes, pipeline.
3. Modeling → Logistic Regression, Random Forest, XGBoost.
4. Tuning & Ensemble → RandomizedSearchCV + VotingClassifier.
5. Evaluation → Recall, F1-score, ROC curve, business interpretation.

## 🚀 Run It Yourself
```bash
git clone https://github.com/emron24/credit-default-prediction.git
cd credit-default-prediction
pip install -r requirements.txt
python scripts/run_preprocessing.py
