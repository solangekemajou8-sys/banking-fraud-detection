# AI-Powered Banking Fraud Detection Platform
## Project Presentation — 15 slides

---

## Slide 1 — Title

### AI-Powered Banking Fraud Detection and Risk Monitoring Platform

**An end-to-end ML project** on real card transactions (IEEE-CIS) and simulated mobile money (PaySim).

*Portfolio presentation — December 2026*

---

## Slide 2 — The Problem

### Why banks need fraud detection

- Fraud costs banks **billions annually**
- **99.9% of transactions are legitimate** — fraud is rare but expensive
- **Manual review** cannot scale — millions of transactions daily
- **Simple rules** miss subtle fraud and generate too many false alarms
- **Modern fraud adapts** — fraudsters learn the rules

> **The question:** can ML detect fraud reliably enough to help investigators — without drowning them in false alarms?

---

## Slide 3 — The Approach

### End-to-end ML pipeline

**Data → Features → Models → Risk scoring → Explainability**

- **Two real datasets**: PaySim (simulated mobile money) + IEEE-CIS (real card transactions)
- **Cross-dataset validation**: Kaggle Credit Card Fraud
- **Behavioural simulator**: demonstrate modern fraud types (ATO, APP fraud, money mules)
- **Full pipeline**: from raw data to risk-scored, explainable alerts

---

## Slide 4 — Data

### The datasets

| Dataset | Rows | Fraud rate | Type |
|---|---|---|---|
| **PaySim** | 6.36M | 0.13% | Simulated mobile money |
| **IEEE-CIS** | 590,540 | 3.5% | Real anonymised card data |
| **Kaggle CC** | 284,807 | 0.17% | Real card transactions (PCA) |

**Key challenges:**
- **Severe class imbalance** — fraud is rare
- **Time-based patterns** — fraud evolves over time
- **Leakage risk** — future info must not contaminate training

---

## Slide 5 — Feature Engineering

### Graph features — the biggest win

**Insight:** account relationships carry fraud signal that transaction-level features miss.

**What we built (past-only, time-ordered):**
- `card1_prior_txns` — prior transaction count for this card
- `card1_prior_frauds` — prior fraud count
- `card1_prior_fraud_rate` — prior fraud rate
- `amt_vs_card_avg` — amount vs card's historical average
- `card_txn_count_24h` — activity burst indicator
- + `C1–C14` (count features), `D1–D15` (time-delta)

**Result:** graph features moved the needle on **both** datasets — PR-AUC **+0.006** (IEEE-CIS), **+0.09** (PaySim).

---

## Slide 6 — Models Compared

### Six ML algorithms evaluated

| Model | IEEE-CIS PR-AUC | Notes |
|---|---|---|
| Logistic Regression | 0.1546 | Baseline — weak |
| Random Forest | 0.5216 | Good, but conservative |
| XGBoost | 0.4904 | Strong |
| **LightGBM** | **0.5719** | **Best — final model** |
| CatBoost | 0.5581 | Comparable |
| Isolation Forest | 0.0501 | Unsupervised — weak standalone |

**Winner: LightGBM** — best ranking quality (PR-AUC) on all datasets.

---

## Slide 7 — Final Model Results

### IEEE-CIS — final model

**Tuned LightGBM** (base + graph + 6 new features + 339 V-features = 393 features)

| Metric | Value |
|---|---|
| **PR-AUC** | **0.5719** |
| ROC-AUC | 0.9146 |
| Precision (threshold 0.80) | **0.6052** |
| Recall (threshold 0.80) | **0.5107** |
| F1 | 0.5539 |
| Alerts raised | 3,437 of 118,534 (2.9%) |

**What this means:** ~60% of alerts are real fraud — workable for an investigator.

---

## Slide 8 — Risk Scoring

### Turning probabilities into decisions

**3 risk bands** (threshold 0.80 for High):

| Band | Transactions | Frauds | Fraud rate |
|---|---|---|---|
| **High** (p ≥ 0.80) | 3,437 | 2,080 | **60.5%** |
| Medium (0.50–0.80) | ~5,500 | ~750 | **~13%** |
| Low (p < 0.50) | ~109,500 | ~1,200 | **~1.1%** |

**Different bands → different workflows:**
- **High** → urgent investigation
- **Medium** → secondary review / monitoring
- **Low** → auto-approve

---

## Slide 9 — Explainability (SHAP)

### Why was this transaction flagged?

**Global top features — IEEE-CIS model:**
1. `card1` (card ID) — 0.54
2. `card1_prior_fraud_rate` — 0.44
3. `card2` — 0.21
4. `card1_prior_frauds` — 0.20
5. `addr1` — 0.20
6. `TransactionAmt` — 0.19
7. `C14` — 0.18
8. `P_emaildomain` — 0.18

**Per-transaction example:**
> "Transaction flagged: **card1_prior_fraud_rate +1.29, C1 +1.10, C13 +0.84** — the model saw prior fraud history + unusual activity patterns."

**Why it matters:** investigators need *reasons*, not just "fraud." Regulators require explainability.

---

## Slide 10 — Validation

### How do we know it works?

**Four complementary forms of validation:**

1. **Hold-out test set** → PR-AUC 0.5719 (real unseen data)
2. **Cross-validation (4 time folds)** → mean 0.6084, std 0.025 — **stable**
3. **Cross-dataset (Kaggle CC)** → PR-AUC **0.7989** — approach generalises
4. **Stress test** → model discriminates real fraud (mean proba 0.68) from legit (0.13)

**Plus:**
- **Leakage audit** — same-timestamp leak found + fixed (Phase 19)
- **Calibration** — Brier score 0.0538 → 0.0209 (Isotonic) — probabilities trustworthy
- **Train-test gap** — acknowledged (train 0.898 vs test 0.571)

---

## Slide 11 — Behavioural Simulator (Separate Experiment)

### What if banks had richer behavioural signals?

**We built a synthetic simulator** (5,000 transactions, 5 scenarios):
- **Account takeover** — new device, failed logins, unusual hour
- **APP fraud** — customer manipulated into authorising payment
- **Money mule** — high inbound + rapid outbound
- **Legitimate unusual** — looks scary but isn't fraud
- **Normal legitimate**

**Results** (realistic — with overlap, not perfect):
- **ATO detection: 94.3%** — multiple signals
- **APP fraud detection: 66.1%** — hard (only new beneficiary differs)
- **Money mule detection: 98.8%**
- **Legit unusual false positive rate: 21.9%**

**Honest caveat:** this is our own design — not real fraud. **Real detection requires real bank data.**

---

## Slide 12 — Key Challenges Solved

### What made this project hard

1. **Class imbalance** — 0.13% fraud in PaySim, 3.5% in IEEE-CIS
2. **Leakage prevention** — time-based splits, audits (found + fixed same-timestamp leak)
3. **Overfitting** — train PR-AUC 0.898 vs test 0.571 — regularisation tried, didn't help
4. **Calibration** — class_weight made probabilities overconfident; Isotonic fixed it
5. **Modern fraud** — APP fraud requires customer context we don't have
6. **Simulator honesty** — first version was too clean (PR-AUC 1.0); redesigned for realistic overlap

---

## Slide 13 — Honest Limitations

### What this project is NOT

- **Not bank-ready** — no real-time pipeline, no monitoring, no compliance
- **Not modern-fraud complete** — APP fraud, mule networks need richer data
- **Not production-tested** — no deployment, no A/B testing
- **Behavioural simulator is synthetic** — our design, not real fraud
- **Class-rate mismatch** — train 0.18%, test 0.75% (PaySim) — affects evaluation
- **No fairness audit** — haven't checked bias across protected groups

**Full gap analysis:** `docs/bank_readiness_assessment.md`

---

## Slide 14 — Portfolio Artifacts

### What's delivered

**Repository:**
- **16 notebooks** — full pipeline (Phases 3 → 19)
- **24 git commits** — documented history
- **README** — covers every phase (results, decisions, limitations)
- **Data dictionary** — every column explained
- **Bank-readiness assessment** — honest gap analysis
- **Reports** — final models, calibrators, SHAP, evaluation metrics

**Code quality:**
- Reproducible notebooks
- Clean code + comments
- Git history with descriptive commits

---

## Slide 15 — Key Takeaways

### What this project demonstrates

**Technical:**
- ✅ Full ML pipeline — data → features → models → risk scoring → explainability
- ✅ Multiple algorithms compared — LightGBM winner (PR-AUC 0.5719)
- ✅ Graph features + behavioural features — real gains
- ✅ Validated from 4 angles — hold-out, CV, cross-dataset, stress test
- ✅ Calibrated, leakage-audited, SHAP-explained

**Mindset:**
- ✅ Honest about limitations — bank-readiness assessment, limitations section
- ✅ No data leakage — audit discipline
- ✅ No fake results — synthetic experiments clearly labelled
- ✅ Reproducible — Git, notebooks, requirements.txt

**The takeaway:** ML fraud detection on real data is **doable** — with careful discipline, **honest** about what works and what doesn't.

---

## Questions?

**Full details:** `README.md` | `docs/bank_readiness_assessment.md` | `portfolio/architecture.md`

*Thank you.*