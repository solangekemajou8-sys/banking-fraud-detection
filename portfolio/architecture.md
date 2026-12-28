# Project Architecture — AI-Powered Banking Fraud Detection Platform

## System overview

```mermaid
flowchart TB
    subgraph DS["DATA SOURCES"]
        A1["PaySim<br/>(simulated mobile money)<br/>6.36M txns, 0.13% fraud"]
        A2["IEEE-CIS<br/>(real card data)<br/>590k txns, 3.5% fraud"]
        A3["Kaggle CC<br/>(cross-dataset)<br/>285k txns, 0.17% fraud"]
        A4["Behavioural Simulator<br/>(synthetic, separate)<br/>5k txns, 31% fraud"]
    end
    
    subgraph FE["FEATURE ENGINEERING"]
        F1["Base features<br/>(raw + cleaned)"]
        F2["Graph features<br/>(card / receiver history)"]
        F3["New features<br/>(amt_vs_avg, activity)"]
        F4["V-features<br/>(IEEE-CIS, anonymised)"]
    end
    
    subgraph ML["MACHINE LEARNING"]
        M1["Logistic Regression<br/>(baseline)"]
        M2["Random Forest<br/>(ensemble)"]
        M3["XGBoost<br/>(boosting)"]
        M4["LightGBM<br/>(winner)"]
        M5["CatBoost<br/>(alternative)"]
        M6["Isolation Forest<br/>(unsupervised)"]
    end
    
    subgraph POST["POST-PROCESSING"]
        P1["Calibration<br/>(Isotonic — Brier 0.0209)"]
        P2["Risk bands<br/>(Low / Medium / High)"]
        P3["SHAP explainability<br/>(global + per-txn)"]
    end
    
    subgraph OUT["OUTPUTS"]
        O1["Final model<br/>(reports/)"]
        O2["Risk-band alerts"]
        O3["SHAP explanations"]
        O4["Evaluation reports"]
    end
    
    DS --> FE
    FE --> ML
    ML --> POST
    POST --> OUT
```

## Components — in detail

### 1. Data sources
- **PaySim** — simulated mobile-money transactions (TRANSFER + CASH_OUT = 2.77M) — baseline dataset.
- **IEEE-CIS** — real anonymised card transactions (590,540) — the flagship dataset.
- **Kaggle CC** — separate cross-dataset validation — confirms the approach generalises.
- **Behavioural simulator** — our own synthetic dataset — demonstrates what modern-fraud signals could add.

### 2. Feature engineering
- **Base features** — raw columns, cleaned + typed.
- **Graph features** (Phases 10, 13) — card/receiver history — past-only, time-ordered, leakage-audited.
- **New features** (Phase 15) — `amt_vs_card_avg`, `card_txn_count_24h`, `card_age_days`, etc.
- **V-features** — 339 anonymised Vesta features (IEEE-CIS) — no invented meanings.
- **Leakage discipline** — no future information; time-based splits; audits (Phases 12, 19).

### 3. Machine learning
- **6 models compared** — LogReg (baseline), Random Forest, XGBoost, LightGBM (winner), CatBoost, Isolation Forest.
- **Winner: LightGBM** — best PR-AUC across datasets.

### 4. Post-processing
- **Calibration** — Isotonic regression (Brier 0.0538 → 0.0209 for IEEE-CIS).
- **Risk bands** — Low / Medium / High — threshold 0.80.
- **SHAP** — global importance + per-transaction explanations.

### 5. Validation
- **Hold-out test set** (time-based 80/20 split).
- **Cross-validation** — 4 time folds — mean PR-AUC 0.6084, std 0.025.
- **Cross-dataset** — Kaggle CC PR-AUC 0.7989.
- **Stress test** — synthetic scenarios (Phase 16).
- **Leakage audits** — PaySim (Phase 12) + IEEE-CIS (Phase 19).

### 6. Outputs
- **Final IEEE-CIS model** — `reports/final_ieee_model.pkl` (PR-AUC 0.5719)
- **Calibrators** — `reports/isotonic_calibrator_ieee.pkl`
- **Risk bands** — `reports/final_ieee_report.json`
- **SHAP analysis** — global + per-transaction
- **Documentation** — README, data dictionary, bank-readiness assessment

---

## Results summary

| Dataset | Model | PR-AUC | Precision | Recall | F1 |
|---|---|---|---|---|---|
| PaySim (base) | LightGBM tuned | 0.5265 | 0.3317 | 0.5904 | 0.4247 |
| PaySim (graph) | LightGBM + graph | 0.6160 | 0.2858 | 0.7171 | 0.4087 |
| **IEEE-CIS (final)** | **LightGBM + graph + 6 new + V** | **0.5719** | 0.6052 | 0.5107 | 0.5539 |
| Kaggle CC | LightGBM | 0.7989 | 0.9818* | 0.7200* | 0.8308* |
| Behavioural simulator | LightGBM | 0.9471 | 0.8700 | 0.8419 | 0.8557 |

*\*At threshold 0.90 for Kaggle CC.*

**Cross-validation (IEEE-CIS):** mean PR-AUC **0.6084**, std 0.0253 — stable across 4 time folds.
**Calibration (IEEE-CIS):** Brier 0.0538 → **0.0209** (Isotonic).
**Calibration (PaySim):** Brier 0.0552 → **0.0044** (Isotonic).

---

## Key design decisions

| Decision | Why |
|---|---|
| **Time-based train/test split** | Fraud evolves — random split leaks future patterns |
| **Class weights (`class_weight='balanced'`)** | Severe class imbalance (fraud is rare) |
| **Threshold tuning on validation** | Not on test — no leakage |
| **Graph features** | Account relationships carry signal (Phases 10, 13) |
| **Leakage audits** | Verified no future info leaks — same-timestamp leak found + fixed |
| **Calibration** | Model probabilities were overconfident — calibrated with Isotonic |
| **SHAP explainability** | Investigator needs "why" — not just "fraud" |
| **Risk bands (L/M/H)** | Different workflows for different confidence levels |
| **Separate experiments** | Kaggle CC + Behavioural simulator are separate — don't affect final model |

---

## Known limitations (see `docs/bank_readiness_assessment.md` for full detail)

- **Not production-ready** — no real-time pipeline, no monitoring, no compliance.
- **Behavioural simulator** — our own design — not proof of real fraud detection.
- **V-features** — anonymised — meaning unknown.
- **Train-test gap** — 0.327 (train PR-AUC 0.898 vs test 0.571) — overfitting acknowledged.
- **Class-rate mismatch** — train vs test distributions differ.
- **APP fraud** — hard to detect even in our simulator (66% detection) — real banks struggle too.

---

## Full project timeline

- **Phase 1–2:** Banking fundamentals + business understanding
- **Phase 3–4:** Data exploration + EDA (PaySim)
- **Phase 5:** Feature engineering (PaySim)
- **Phase 6:** ML models — 5 models compared — LightGBM wins
- **Phase 7:** SHAP explainability (PaySim)
- **Phase 9:** IEEE-CIS baseline model
- **Phase 10:** Graph analytics (PaySim)
- **Phase 11:** Calibration (PaySim)
- **Phase 12:** Leakage audit (PaySim)
- **Phase 13:** Graph features (IEEE-CIS)
- **Phase 14:** Validation (CV + Kaggle CC cross-dataset)
- **Phase 15:** Model improvement (IEEE-CIS) — new features
- **Phase 16:** Stress test
- **Phase 17:** Behavioural simulator
- **Phase 18:** Bank-readiness assessment
- **Phase 19:** IEEE-CIS completion — leakage audit + SHAP + calibration
- **Phase 20:** Portfolio package (this)

---

*Architecture document — last updated: December 2026*