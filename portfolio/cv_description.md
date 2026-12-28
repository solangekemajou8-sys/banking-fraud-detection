# Project Description — CV / LinkedIn / Interview

## 1) CV/Resume entry (short — 4 bullets)

**AI-Powered Banking Fraud Detection Platform** (Portfolio Project)
*Python, LightGBM, SHAP, NetworkX, Git, IEEE-CIS, PaySim*
- Built end-to-end fraud detection pipeline on **IEEE-CIS (590k real card transactions)** and **PaySim (6.36M simulated mobile money)** — from data exploration to risk scoring.
- Engineered **graph features** (card/receiver history) and **behavioural features** — improved PR-AUC from **0.5654 → 0.5719** on IEEE-CIS, and **0.5265 → 0.6160** on PaySim.
- Compared **6 ML models** (LogReg, RF, XGBoost, LightGBM, CatBoost, Isolation Forest) — LightGBM best; calibrated probabilities with **Isotonic regression (Brier 0.0538 → 0.0209)**.
- Validated with **hold-out + 4-fold cross-validation** (mean PR-AUC 0.6084, std 0.025) + **cross-dataset (Kaggle CC 0.7989)** + **leakage audit + SHAP explainability**.

---

## 2) LinkedIn project section (200–300 words)

### AI-Powered Banking Fraud Detection and Risk Monitoring Platform

**An end-to-end machine learning project on real card transactions.**

Fraud is rare but costly — and modern fraud adapts. This project builds a complete fraud detection pipeline — from raw data to explainable, risk-scored alerts.

**What I built:**

- **Pipeline on two datasets** — IEEE-CIS (590k real anonymised card transactions) and PaySim (6.36M simulated mobile-money transactions).
- **Graph features** — card/receiver history (prior transactions, prior frauds, activity bursts) — past-only, time-ordered, leakage-audited. These features moved PR-AUC from 0.5654 → **0.5719** (IEEE-CIS) and 0.5265 → **0.6160** (PaySim).
- **6 ML models compared** — Logistic Regression, Random Forest, XGBoost, LightGBM, CatBoost, Isolation Forest. **LightGBM** was the winner.
- **Risk scoring** — 3 bands (Low/Medium/High) with threshold 0.80 → **60.5% of alerts are real fraud**.
- **Explainability** — SHAP global + per-transaction — investigators see *why* a transaction was flagged.
- **Validation** — hold-out test, 4-fold cross-validation (stable, std 0.025), cross-dataset (Kaggle CC 0.7989), leakage audits.
- **Calibration** — Isotonic regression (Brier 0.0538 → 0.0209) — probabilities are trustworthy.

**What this project taught me:**
- **Leakage discipline** — time-based splits, audits, past-only features.
- **Honest evaluation** — PR-AUC over accuracy; cross-validation over single split.
- **Explainability** — SHAP is not optional in a bank — it's how you convince investigators.
- **Honest limitations** — a bank-readiness assessment documents what's still missing (real-time pipeline, monitoring, compliance).

**Tech:** Python, LightGBM, SHAP, NetworkX, scikit-learn, XGBoost, CatBoost, Git.

**Full project:** https://github.com/solangekemajou8-sys/banking-fraud-detection

---

## 3) LinkedIn post (short update)

**New project — AI-Powered Banking Fraud Detection Platform** 🚨

I built an end-to-end fraud detection system on **real card transactions (IEEE-CIS)** and **simulated mobile money (PaySim)**.

**Highlights:**
- **PR-AUC 0.5719** on real IEEE-CIS (590k transactions) — after adding graph features (card history)
- **6 ML models compared** — LightGBM best
- **Calibrated probabilities** (Brier 0.0538 → 0.0209)
- **SHAP explainability** — for each alert, why it was flagged
- **Validated** across time folds and datasets (Kaggle CC — PR-AUC 0.7989)
- **Honest limitations** — the bank-readiness assessment documents what's still missing

**Key lesson:** in fraud detection, *how you validate* matters as much as the model. Time-based splits, leakage audits, and honest calibration — that's what makes results trustworthy.

**Tech stack:** Python, LightGBM, SHAP, NetworkX, scikit-learn, XGBoost, CatBoost.

Full details: https://github.com/solangekemajou8-sys/banking-fraud-detection

#MachineLearning #DataScience #FraudDetection #Fintech #Python

---

## 4) Interview talking points — 1-minute pitch

**"Tell me about a project you're proud of."**

> *"I built an end-to-end fraud detection platform on real card transactions — the IEEE-CIS dataset, 590,000 transactions. The core challenge was that fraud is rare — only 3.5% of transactions — and there's serious leakage risk if you're not careful.*
>
> *The biggest win was **graph features** — I computed card history features (prior fraud count, prior fraud rate, activity bursts) — past-only, time-ordered. That alone moved PR-AUC from 0.565 to **0.5719**. Then I added behavioural features — amount vs the card's historical average, activity bursts — and calibrated the probabilities with Isotonic regression — Brier score went from 0.054 to 0.021.*
>
> *I compared six ML models — LightGBM won. Validated with hold-out, 4-fold cross-validation, and cross-dataset on Kaggle Credit Card Fraud — PR-AUC 0.799 there.*
>
> *What I'm most proud of is the **honesty** — I documented a bank-readiness assessment — what this project is NOT. It's not production-ready — no real-time pipeline, no monitoring, no compliance. The methodology is strong — the deployment work isn't done yet. That distinction matters."*

---

## 5) 30-second elevator pitch

> *"An end-to-end fraud detection project on real card transactions. ML pipeline — graph features, LightGBM, SHAP explainability, calibration. Validated across time folds and datasets. Honest about limitations — documented in a bank-readiness assessment."*

---

*Last updated: December 2026*