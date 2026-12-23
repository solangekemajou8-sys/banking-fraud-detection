# Bank-Readiness Assessment
## AI-Powered Banking Fraud Detection and Risk Monitoring Platform

**Date:** December 2026
**Author:** Project owner
**Purpose:** Honest assessment of what this project demonstrates and what would be required for actual bank deployment.

---

## Executive Summary

This project builds an end-to-end fraud detection platform on two datasets — **PaySim** (simulated mobile-money) and **IEEE-CIS** (real anonymised card transactions) — plus a **behavioural simulator** to demonstrate modern fraud types.

**What it achieves:**
- IEEE-CIS best model: PR-AUC **0.5713** — validated via hold-out test set, cross-validation (stable, std 0.025), and cross-dataset (Kaggle CC 0.7989).
- PaySim graph model: PR-AUC **0.6160**.
- Behavioural simulator: PR-AUC **0.9471** — demonstrating what modern-fraud detection could achieve with behavioural signals.

**What it does NOT achieve:**
- It is **NOT bank-ready**. A real bank deployment requires capabilities this project doesn't have — see [What a real bank would need](#what-a-real-bank-would-need).

**Honest conclusion:** The project demonstrates **validated fraud detection methodology** on real and simulated data — a solid **prototype**. It is **not** a deployable banking system. The gap is documented below — and it is **solvable** with the right resources.

---

## Part 1 — What this project demonstrates

### Technical capabilities
- **Full data pipeline**: ingestion → cleaning → feature engineering → model training → evaluation → explainability → risk scoring.
- **Multiple ML methods**: Logistic Regression, Random Forest, XGBoost, LightGBM, CatBoost, Isolation Forest.
- **Feature engineering on real data**: 393 features (base + graph + new features + V-features), all leakage-audited.
- **Graph analytics**: receiver-history features (`card1_prior_txns`, `card1_prior_frauds`, etc.) — improved IEEE-CIS PR-AUC from 0.5654 → 0.5713.
- **Calibration**: Isotonic recalibration reduced Brier score from 0.0552 → 0.0044.
- **Explainability**: SHAP global + per-transaction explanations — matched EDA findings.
- **Risk scoring**: Low/Medium/High bands — decision support for investigators.
- **Validation**: hold-out test set + 4-fold cross-validation + cross-dataset (Kaggle CC).

### Validated results (IEEE-CIS — real data)
- PR-AUC: **0.5713** (test set)
- Precision: **0.6110** | Recall: **0.5114** | F1: **0.5568**
- At threshold 0.80: 3,409 alerts of 118,534 transactions (1.3%) — **61% of alerts are real fraud**.
- **Stable across 4 time folds** (mean PR-AUC 0.6084, std 0.0253).
- **Generalises to Kaggle CC** (PR-AUC 0.7989).

### Validation honesty
- **Class-rate mismatch** (train 3.5%, test 3.4%) — documented.
- **Train-test gap** (train PR-AUC 0.898 vs test 0.571) — overfitting acknowledged; regularisation didn't help.
- **Same-step leakage** in graph features — found and fixed (Phase 12).
- **Calibration** — confirmed and fixed (Phase 11).
- **Stress test** (Phase 16) — revealed the model needs *full* fraud signal combinations, not single-feature changes.

---

## Part 2 — What this project does NOT demonstrate

### It is not production-ready
- **No streaming pipeline** — offline batch training only. Real banks need **real-time scoring** (< 1 second per transaction).
- **No monitoring** — no drift detection, no model performance tracking over time, no retraining pipelines (Phase 11 of original roadmap — not done).
- **No model versioning / experiment tracking** — MLflow not used.
- **No deployment** — no API, no container, no infrastructure-as-code.
- **No A/B testing framework** — how would the bank compare this model to their current one in production?

### It does not model modern fraud realistically
- **PaySim** is simulated — fraud patterns are artificial.
- **IEEE-CIS** is real card data — but **anonymised** (V-features have no business meaning), and covers only **card transactions** — not APP fraud, account takeover, money-mule networks.
- **Behavioural simulator** — our own design. **The model learns our patterns, not real fraud.**
- **APP fraud** — hardest in our simulator (66% detection) — **real banks also struggle** for the same reason: customer *authorises* the payment → looks normal.
- **Account takeover, money mule** — modelled in our simulator — but real banks have *richer* signals (device fingerprint, session, IP, call context) that our simulator can't replicate.

### It lacks critical banking features
- **No customer investigation workflow** — a real fraud team needs case management, notes, escalation, appeals, customer contact.
- **No regulatory compliance** — no SAR/STR filing, no AML/KYC checks, no audit trail.
- **No fairness / bias testing** — we haven't checked whether the model discriminates across protected groups (gender, age, ethnicity, geography).
- **No GDPR compliance** — no data subject rights, no consent tracking, no retention policy.
- **No human-in-the-loop validation** — a real bank would validate alerts with investigators before blocking.
- **No cost model** — our threshold 0.80 is chosen on validation; a real bank would need to quantify **cost of false positive vs false negative** — in euros.

### It lacks a data strategy
- **No real customer data** — only public datasets.
- **No ground-truth feedback loop** — a real bank learns from confirmed cases; our model is static.
- **No retraining triggers** — how would we know when to retrain?
- **No data governance** — ownership, lineage, quality SLAs.

---

## Part 3 — What a real bank would need

### Data infrastructure
| Requirement | Current state | Gap |
|---|---|---|
| Real-time transaction stream | Offline CSV | Need Kafka / streaming pipeline |
| Real labelled fraud | Public datasets | Need bank's confirmed cases |
| Customer history (device, session, IP) | Partial (card1, email, device type) | Need full behavioural history |
| Beneficiary network | Graph features only (card1) | Need full account-relationship graph |
| Ground-truth labels for retraining | Static labels | Need continuous feedback loop |
| Data retention & GDPR controls | Not implemented | Need compliance framework |

### Model lifecycle
| Requirement | Current state | Gap |
|---|---|---|
| Model versioning | Manual Git commits | Need MLflow or equivalent |
| Experiment tracking | Manual notebooks | Need structured tracking |
| Deployment pipeline | Not deployed | Need Docker/API/CI-CD |
| Model monitoring | Not implemented | Need drift detection + performance monitoring |
| Retraining triggers | Not implemented | Need automated retraining on drift |
| A/B testing | Not implemented | Need champion/challenger framework |
| Model registry | Not implemented | Need central registry with metadata |

### Compliance & governance
| Requirement | Current state | Gap |
|---|---|---|
| Regulatory audit trail | Not implemented | Need full decision log |
| SAR/STR filing support | Not implemented | Need investigator workflow |
| GDPR data subject rights | Not implemented | Need right-to-explanation, right-to-erasure |
| Fairness / bias testing | Not tested | Need fairness metrics across protected groups |
| Model risk management | Not implemented | Need model governance policy |
| Explainability for regulators | SHAP done (PaySim only) | Need SHAP for IEEE-CIS + full explanation pipeline |
| Customer communication | Not implemented | Need notification workflow for blocked transactions |

### Operations & human workflow
| Requirement | Current state | Gap |
|---|---|---|
| Alert queue | Risk bands only | Need case management system |
| Investigator interface | No UI | Need Power BI or web app |
| Customer appeal flow | Not implemented | Need appeal system |
| False positive feedback | Not implemented | Need investigator feedback loop |
| Capacity-based thresholds | Threshold on validation | Need investigation capacity quantification |
| Costs quantification | Not done | Need cost model (FP vs FN in euros) |

---

## Part 4 — The gap in honest terms

### What a bank would need to go from this prototype to production

**Minimum viable production deployment** — a realistic path:

1. **Data foundation** (~6 months)
   - Real-time transaction pipeline (Kafka/streaming)
   - Customer history store (device, session, IP, beneficiary history)
   - Ground-truth label pipeline (confirmed fraud from investigators)
   - Data quality SLAs and monitoring

2. **Model productionisation** (~3 months)
   - MLflow for experiment tracking + model registry
   - Deployment infrastructure (Docker + API + CI-CD)
   - Real-time scoring service (sub-second)
   - A/B testing framework

3. **Governance** (~6 months)
   - Model risk management framework
   - Fairness testing (across protected groups)
   - GDPR compliance (explainability, right-to-erasure)
   - Audit trail + SAR/STR filing
   - Model documentation (per internal policy)

4. **Human-in-the-loop** (~3 months)
   - Case management UI
   - Investigator workflow
   - Customer notification / appeal process
   - Feedback loop into retraining

5. **Monitoring & maintenance** (~ongoing)
   - Drift detection
   - Performance monitoring
   - Retraining pipelines
   - Incident response procedures

**Total realistic timeline:** 12–18 months for a production system.
**Team required:** data engineers, ML engineers, data scientists, risk analysts, compliance team.

### What our project delivers toward that path
- ✅ **Validated ML pipeline** — ready to port to real data.
- ✅ **Feature engineering methodology** — graph + behavioural features proven to help.
- ✅ **Explainability** — SHAP demonstrates how to explain decisions.
- ✅ **Validation methodology** — hold-out + CV + cross-dataset.
- ✅ **Honest documentation** — gaps identified, not hidden.

### What our project does NOT deliver
- ❌ Real-time infrastructure — needs engineering.
- ❌ Real bank data — needs partnership/data sharing.
- ❌ Compliance / governance — needs regulatory work.
- ❌ Human workflow — needs product work.
- ❌ Production deployment — needs engineering.

---

## Part 5 — Conclusions

### Summary

This project is a **serious prototype** — not a bank-ready system. It demonstrates:

1. **A working fraud detection methodology** — validated on real data (IEEE-CIS) and cross-validated across time and datasets.
2. **A modern-fraud approach** — graph analytics, behavioural features — improving PR-AUC 0.5654 → 0.5713.
3. **A demonstration of potential** — the behavioural simulator (PR-AUC 0.9471) shows what's achievable with proper signals.
4. **Honest validation** — calibration, leakage audit, stress test — validated from multiple angles.

**What's missing for bank-readiness:**
- Infrastructure (real-time, deployment, monitoring)
- Data (real customer data, feedback loop)
- Compliance (GDPR, fairness, model risk management)
- Human workflow (case management, appeals, feedback)
- Cost model (FP vs FN quantification)

**These are solvable** — with the right resources (team, time, data access). The methodology is sound; the productionisation is engineering work.

### For a real bank — how to use this project

**As a proof-of-concept** — shows the bank:
- ✅ The methodology works.
- ✅ Feature engineering is valuable.
- ✅ Validation approach is credible.
- ✅ Explainability is possible.
- ✅ Graph analytics + behavioural features help.

**As a training / knowledge asset** — the bank's data science team can learn from:
- The pipeline (Phase 3 → 15)
- The validation approach (Phase 14)
- The calibration approach (Phase 11)
- The leakage audit (Phase 12)

**As a starting point** — a real deployment would use this project as a **baseline**:
- Replace IEEE-CIS with real customer data.
- Add real-time infrastructure.
- Add compliance / governance.
- Add monitoring.
- Add human-in-the-loop workflow.

---

**Author's honest statement:**

*"This project is not bank-ready. No portfolio project is. What it demonstrates is a well-validated fraud detection methodology — with honest limitations, honest calibration, honest validation. It answers the question 'can we detect fraud from transaction data with ML?' — yes, we can, with 51% recall and 61% precision on real card transactions, cross-validated. What it does NOT answer is 'can we deploy this in a bank today?' — no, not without the productionisation work above. The methodology is strong; the deployment is not. That distinction is honest — and that's the point of this assessment."*

---

**End of assessment.**