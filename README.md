# Transaction Fraud Detection & Monitoring

> Detecting fraudulent transactions while balancing fraud caught against false-alert volume.

**Tools:** Python (pandas, scikit-learn), SQL

---

## Business Problem
The Financial Crime / AML unit wants to reduce fraud losses without overwhelming analysts with false positives. The goal is high recall at a realistic alert budget.

## Data
PaySim synthetic mobile-money transactions (6.3M rows) — https://www.kaggle.com/datasets/ealaxi/paysim1  •  Alternative: ULB Credit Card Fraud (284k rows).

> Raw data is **not** committed to this repo (see `.gitignore`). Download it from the source link above and place it in `data/raw/`.

## Approach
1. Transaction profiling (SQL) — velocity, balance-delta and time-of-day features
2. Class-imbalance handling — under-sampling, SMOTE, class weights
3. Modeling — logistic baseline → Random Forest / Gradient Boosting
4. Evaluation — precision, recall, F1; PR & ROC curves
5. Threshold analysis — confusion-matrix simulator at each cut-off
6. Monitoring view — alert-queue logic and a daily summary

## Key Findings
- Recall of X% at an alert budget of Y/day (fill in)
- Strongest signals: <fill in> (e.g. transaction type, amount, balance delta)
- Trade-off: each +1% recall costs ~Z extra false alerts (fill in)

## Dashboard / Visuals
_Add a screenshot of your dashboard here once built:_

![Dashboard](images/dashboard.png)

## Recommendation
_The decision you would advise and its estimated impact (fill in)._

## Success Criteria
Recall ≥ 0.80 at a realistic alert budget; clear precision–recall trade-off with business cost.

## Repository Structure
```
data/raw/         raw source data (gitignored - download separately)
data/processed/   cleaned outputs
sql/              cleaning & query scripts
notebooks/        Python EDA & modeling
dashboard/        Power BI .pbix + exports
reports/          memo / slide deck (PDF/PPTX)
images/           charts used in this README
```

## How to Reproduce
```bash
pip install -r requirements.txt
# 1. Download the dataset (link above) into data/raw/
# 2. Run SQL cleaning scripts in sql/
# 3. Run the notebooks in notebooks/
# 4. Open the Power BI file in dashboard/
```

---
*Part of an 8-week data analyst portfolio (banking & consulting focus).*
