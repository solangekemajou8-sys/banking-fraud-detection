# Demo Script — 5-Minute Project Walkthrough

**Goal:** in 5 minutes, show what the project does, why it matters, and what it achieved.

---

## Timing structure

| Part | Duration | What |
|---|---|---|
| 1 — Problem | 30 sec | Why fraud detection matters |
| 2 — Data | 45 sec | The datasets — the scale |
| 3 — The approach | 90 sec | Features + models |
| 4 — Results | 60 sec | Numbers |
| 5 — Explainability | 30 sec | SHAP — why it flagged |
| 6 — Validation + limitations | 45 sec | How we know it works + what it doesn't do |

---

## Part 1 — Problem (30 sec)

**Say:**
> *"Banks process millions of transactions. Fraud is very rare — usually under 1% — but very expensive. Manual review doesn't scale, and simple rules miss subtle fraud.*
>
> *The challenge: build an ML system that catches fraud reliably enough to help investigators — without drowning them in false alarms."*

**Show:** Nothing — just talk.

---

## Part 2 — Data (45 sec)

**Say:**
> *"I used two datasets. PaySim — 6 million simulated mobile-money transactions — as a baseline. And IEEE-CIS — 590,000 real anonymised card transactions — the flagship dataset.*
>
> *Fraud rates: 0.13% in PaySim, 3.5% in IEEE-CIS — both severely imbalanced. This is the classic fraud-detection challenge."*

**Show:** `README.md` section "Datasets" — or `portfolio/project_summary.md` — the datasets table.

---

## Part 3 — Approach (90 sec)

**Say:**
> *"The biggest win was feature engineering. I built graph features — card and receiver history — prior fraud counts, prior fraud rates, amount vs the card's historical average.*
>
> *These features are computed in time order — past-only — leakage-audited. No future information leaks.*
>
> *Then I compared six ML models — Logistic Regression, Random Forest, XGBoost, LightGBM, CatBoost, and Isolation Forest. LightGBM won on PR-AUC — which is the honest metric for imbalanced data — because accuracy is meaningless when fraud is 0.13%."*

**Show:** `portfolio/architecture.md` — the Mermaid diagram — shows the pipeline.

Then open `notebooks/11_improvement.ipynb` — scroll to the training cell — show the params + evaluation.

---

## Part 4 — Results (60 sec)

**Say:**
> *"On IEEE-CIS — the real data — the final model achieves PR-AUC 0.5719. Precision 60.5% — of every 100 alerts, 60 are real fraud. Recall 51% — it catches about half the frauds.*
>
> *At threshold 0.80, the model raises about 3,437 alerts out of 118,534 test transactions — that's 2.9% of transactions. Workable for a fraud investigation team.*
>
> *On PaySim with graph features — PR-AUC 0.6160. And for cross-dataset validation — Kaggle Credit Card Fraud — PR-AUC 0.7989."*

**Show:** `portfolio/project_summary.md` — "What it achieves" section.

Or open `reports/final_ieee_report.json` — show the metrics + risk bands.

---

## Part 5 — Explainability (30 sec)

**Say:**
> *"Fraud detectors need to explain themselves. For every alert, the model gives a reason using SHAP.*
>
> *Example: 'Flagged because card1_prior_fraud_rate contributed +1.29, C1 +1.10, C13 +0.84.' The investigator sees why — not just 'the model said fraud.'"*

**Show:** `portfolio/presentation.md` — Slide 9 (Explainability) — or open the SHAP global importance CSV.

---

## Part 6 — Validation + limitations (45 sec)

**Say:**
> *"To know it works, I validated from four angles: hold-out test set, 4-fold cross-validation — mean PR-AUC 0.6084, std 0.025 — cross-dataset on Kaggle Credit Card Fraud, and stress tests.*
>
> *Plus I audited for leakage — found and fixed a same-timestamp leak — and calibrated the probabilities with Isotonic regression — Brier score from 0.054 to 0.021.*
>
> *Honest limitations: it's NOT bank-ready. No real-time pipeline, no monitoring, no compliance. I documented this in a bank-readiness assessment — the methodology is validated, but production deployment needs real infrastructure."*

**Show:** `docs/bank_readiness_assessment.md` — the executive summary.

---

## Key talking points (for Q&A)

If asked:

**"Why PR-AUC instead of accuracy?"**
> *"Fraud is 0.13% of transactions. Predicting 'not fraud' for everything gives 99.87% accuracy and catches zero fraud. PR-AUC directly measures how well the model identifies the rare fraud class."*

**"How did you handle class imbalance?"**
> *"Class weights — `class_weight='balanced'` — and threshold tuning. Not SMOTE — it can distort feature distributions."*

**"What was the biggest challenge?"**
> *"Preventing data leakage. Graph features — card history — must be computed using only past data. I ran a full leakage audit and found a same-timestamp leak — transactions at the same second could see each other. I fixed it by shuffling within the timestamp."*

**"What would you do differently in production?"**
> *"Add real-time pipeline, monitoring for drift, and an investigator feedback loop. The bank-readiness assessment documents the full gap list."*

---

*Demo script — December 2026*