# Project Summary — AI-Powered Banking Fraud Detection Platform

**One-page executive overview**

---

## What it is

An end-to-end **machine learning fraud detection platform** built on **real card transactions** (IEEE-CIS — 590,540 rows) and **simulated mobile-money transactions** (PaySim — 6.36M rows), demonstrating the full pipeline from raw data to explainable, risk-scored fraud alerts.

**Built with:** Python, LightGBM, XGBoost, CatBoost, SHAP, NetworkX, scikit-learn.

---

## What it achieves

### The flagship result — IEEE-CIS (real data)

| Metric | Value |
|---|---|
| **PR-AUC** | **0.5719** |
| ROC-AUC | 0.9146 |
| **Precision** (threshold 0.80) | **0.6052** |
| **Recall** (threshold 0.80) | **0.5107** |
| **F1** | 0.5539 |
| Alerts raised | 3,437 of 118,534 (2.9%) |

**What this means:** the model raises an alert on ~3% of transactions — **~60% of those alerts are real fraud**. Investigators can work through them in priority order.

### Other validated results

| Dataset | Model | PR-AUC |
|---|---|---|
| PaySim (base) | LightGBM tuned | 0.5265 |
| **PaySim (graph features)** | LightGBM + graph | **0.6160** |
| **IEEE-CIS (final)** | LightGBM + graph + new features + V | **0.5719** |
| Kaggle CC (cross-dataset) | LightGBM | 0.7989 |
| Behavioural simulator (demo) | LightGBM | 0.9471 |

**Cross-validation (IEEE-CIS):** mean PR-AUC **0.6084**, std 0.0253 — stable across 4 time folds.

---

## What makes it work

### 1. Graph features
Card/receiver history — computed in time order, past-only, **leakage-audited**:
- `card1_prior_frauds` — prior fraud count on the card
- `card1_prior_fraud_rate` — prior fraud rate
- `amt_vs_card_avg` — amount vs card's historical average
- `card_txn_count_24h` — activity burst indicator

**Improvement:** PR-AUC **+0.006** on IEEE-CIS (0.5654 → 0.5719) — **+0.09** on PaySim (0.5265 → 0.6160).

### 2. Model choice
Compared **6 ML models** (LogReg, Random Forest, XGBoost, LightGBM, CatBoost, Isolation Forest) — **LightGBM** won on PR-AUC — **the honest metric for imbalanced fraud data**.

### 3. Explainability
**SHAP** global + per-transaction — for each alert, the model gives a **reason**:
> *"Flagged because: card1_prior_fraud_rate +1.29, C1 +1.10, C13 +0.84."*

### 4. Calibration
The model's probabilities were **overconfident** (Brier 0.0538). **Isotonic regression** brought it to **0.0209** — the probabilities now mean what they say.

### 5. Validation — 4 angles
- **Hold-out test set** (time-based 80/20 split) → PR-AUC 0.5719
- **4-fold cross-validation** (different time windows) → mean 0.6084, std 0.025
- **Cross-dataset** (Kaggle CC) → PR-AUC 0.7989
- **Stress test** → model separates real fraud (proba 0.68) from legit (0.13)

### 6. Leakage discipline
- **Time-based splits** — train on earlier data, test on later
- **Audits** — verified no future leakage; found + fixed a same-timestamp leak
- **Past-only features** — every history feature is computed using only prior transactions

---

## What it does NOT claim

- **Not production-ready** — no real-time pipeline, no monitoring, no compliance, no deployment.
- **Not modern-fraud complete** — APP fraud, account takeover, money-mule networks need richer signals than our data has.
- **Not proven in production** — no A/B tests, no real bank data.
- **Not fairness-audited** — no bias testing across protected groups yet.
- **Behavioural simulator is our design** — not a real fraud detector.

**Full gap analysis:** `docs/bank_readiness_assessment.md`

---

## What it demonstrates

- ✅ **A validated ML methodology** for fraud detection on real data
- ✅ **Feature engineering** (graph + behavioural) — real, measurable gains
- ✅ **Explainability + calibration** — production-grade ML hygiene
- ✅ **Honest validation** — multiple angles, no cherry-picking
- ✅ **Honest limitation documentation** — what's missing, what would be needed

**Portfolio-ready for:** data scientist, ML engineer, fraud analytics roles.

---

## Project scale

- **24 git commits** across 19 phases
- **16 notebooks** — full pipeline from raw data to final model
- **4 datasets** — 2 real (PaySim, IEEE-CIS), 1 cross-dataset (Kaggle CC), 1 synthetic (behavioural simulator)
- **6 ML models** compared
- **Full documentation** — README (covering every phase), data dictionary, bank-readiness assessment

---

## How to reproduce

```bash
git clone <repo-url>
cd banking-fraud-detection
pip install -r requirements.txt
# Download PaySim + IEEE-CIS from Kaggle
# Run notebooks 01 → 16 in order
```

---

*One-page project summary — December 2026*