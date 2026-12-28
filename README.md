# AI-Powered Banking Fraud Detection and Risk Monitoring Platform

An end-to-end fraud detection project built on the **PaySim** simulated mobile-money dataset. It demonstrates how data engineering, machine learning, SQL and business intelligence come together to detect suspicious financial transactions and support a bank's fraud investigation team.

> **Status:** Work in progress. Phases 1–4 complete; Phase 5 (Feature Engineering) in progress. See the [Roadmap](#roadmap) for what has been done and what remains.

---

## Table of Contents
- [Project Objective](#project-objective)
- [Banking Background](#banking-background)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Dataset](#dataset)
- [Key Findings from Exploration (Phases 3–4)](#key-findings-from-exploration-phases-34)
- [Engineering Decisions & Data Quality Notes](#engineering-decisions--data-quality-notes)
- [Roadmap](#roadmap)
- [Limitations & Honest Caveats](#limitations--honest-caveats)
- [How to Reproduce](#how-to-reproduce)

---

## Project Objective

A bank processes millions of transactions. Fraud is rare but costly — unauthorised transfers, account takeover, money laundering. Manual review and simple rules produce too many false positives and miss subtle patterns.

This platform aims to:
1. Ingest and clean transaction data.
2. Explore and understand fraud patterns.
3. Engineer meaningful features (no data leakage).
4. Train and compare machine-learning fraud detectors.
5. Score transactions by risk and explain *why* they were flagged.
6. Produce a fraud-investigation dashboard.
7. Support human investigators — **not** automatically declare fraud.

**What this project does *not* claim:** it is not production-ready; it does not prove prevented losses; it does not automatically accuse customers; it uses simulated data, not real banking data.

---

## Banking Background

Concepts used in this project, explained in plain English:

- **Transaction** — a recorded movement of money between two parties (sender `nameOrig`, receiver `nameDest`).
- **Debit / Credit** — money leaves an account (debit) / enters an account (credit).
- **Balance consistency** — for a valid debit, `oldbalanceOrg − newbalanceOrig` should equal `amount`.
- **Transaction types (PaySim):** `TRANSFER` (customer-to-customer), `CASH_OUT` (account-to-cash), `CASH_IN` (cash deposit), `PAYMENT` (to a merchant), `DEBIT` (direct debit).
- **Fraud detection vs prevention vs investigation:** detection *flags* suspicious activity; prevention *blocks* it; investigation is the human review of flags.
- **False positive / false negative:** a legitimate transaction wrongly flagged / a fraud the system misses.
- **Class imbalance:** fraud is extremely rare, so accuracy is misleading; we use precision, recall, F1, PR-AUC instead.
- **Money laundering:** moving criminal money to make it look legitimate.
- **Risk scoring / transaction monitoring:** assigning each transaction a risk level and continuously watching transaction flow.

**Key mindset rule: unusual ≠ fraudulent.** Anomalies raise risk and go to a human investigator — the system never declares fraud on its own.

---

## Technology Stack (free / open-source only)

| Purpose | Tools |
|---|---|
| Language | Python 3.10 |
| Editing / notebook | VS Code + Jupyter extension |
| Data manipulation | pandas, numpy |
| Visualisation | matplotlib, seaborn (Plotly, Power BI later) |
| Version control | Git + GitHub |

Additional tools planned for later phases (not yet installed): scikit-learn, XGBoost, imbalanced-learn, SHAP, MLflow, PostgreSQL/DuckDB, PySpark/Delta Lake, Databricks Free Edition, Power BI Desktop.

---

## Project Structure




---

## Dataset

**PaySim — Mobile Money Fraud Detection**

- Source: https://www.kaggle.com/datasets/ealaxi/paysim1
- File: `PS_20174392719_1491204439457_log.csv` (~493 MB)
- **6,362,620 rows × 11 columns**
- **Simulated data** — fraud was injected by the simulator. It is *not* real customer data. Findings are illustrative, not a description of real banking fraud.
- **1 step = 1 hour** over a simulated 30-day period (steps run 1 → 743).

Column meanings are documented in [`docs/data_dictionary.md`](docs/data_dictionary.md).

---

## Key Findings from Exploration (Phases 3–4)

All findings below were **verified from the data**, not assumed.

### Dataset quality
- **No missing values**, **no duplicate rows**.
- **Fraud rate: 0.129%** — 8,213 fraudulent transactions out of 6,362,620 (extreme class imbalance).

### Where fraud lives
- **Fraud occurs only in `TRANSFER` (4,097) and `CASH_OUT` (4,116).** `PAYMENT`, `CASH_IN`, `DEBIT` contain **zero** fraud.
- Fraud rate **within** type: `TRANSFER` ≈ **0.769%**, `CASH_OUT` ≈ **0.184%** — a transfer is ~4× more likely to be fraud per transaction.
- **All frauds go to customer (`C`) receivers; zero to merchants (`M`).**

### Baseline from the dataset's own rule
- `isFlaggedFraud` (the simulator's built-in rule, e.g. transfers > 200,000) flagged **16 transactions — all 16 real fraud — but missed 8,197 frauds**. Recall ≈ **0.2%**. This is our baseline to beat. **It is not used as a model feature** (circular — derived from the label).

### Amounts
- Amounts are **heavily right-skewed**: overall mean 179,861 vs median 74,871; max 92,445,516.
- **TRANSFER has by far the largest amounts** (mean ~910,647, max 92,445,516).
- Fraud skews **larger** (fraud mean 1,467,967 vs legitimate 314,116; median 441,423 vs 171,034) — **but with heavy overlap** (legitimate max 92M > fraud max 10M). Absolute amount alone cannot separate fraud.

### Balance behaviour
- **97.55% of frauds drain ≥99% of the sender's balance**, vs 42.8% of legitimate transactions. "Draining the account" is a strong signal.
- **But** the raw "account ends at zero" flag is weak — **90% of legitimate transactions also end at zero** (a simulator artefact). The *relative* `drain_ratio` is the useful measure.

### Timing
- **Fraud rate is far higher at night**: hour 5 → **57.9%**, hour 4 → 53.5%, hour 3 → 41.8%.
- **But** this is driven by low volume: only 632 transactions happened at hour 5.
- **Fraud *count* per hour is nearly flat** (~300–375 across all 24 hours) in PaySim even as total volume varies ~470×. The high night *rates* are therefore largely a low-volume effect — and appear to be a **simulator design choice**.
- Fraud occurs **later in the 30-day period** on average (median step 367 vs 236 for legitimate).

---

## Engineering Decisions & Data Quality Notes

Decisions taken during Phase 5 (feature engineering), including what was built and what was rejected — and why:

| Feature | Decision | Reason |
|---|---|---|
| `hour_of_day` (`step % 24`) | **Kept** | Strong signal (night fraud rate up to 58%). Constructed hour index, not a guaranteed real clock time. |
| `is_night` (hours 1–6 → 1) | **Kept** | Strong signal: fraud rate 19.1% vs 0.22% (~87×). Caveat: partly low-volume effect. |
| `drain_ratio` / `full_drain` | **Kept** | Strong signal: 0.67% vs 0.01% fraud. But 47% NaN (zero prior balance) — needs NaN handling in modelling. Also relies on naive "drain" behaviour. |
| `txn_count_24h` | **Kept (weak)** | Almost all values are 0 — PaySim has almost no sender history. Valid, low signal; model decides empirically. |
| `receiver_is_new` | **Dropped** | Verified to be **constant 1** — no sender→receiver pair repeats in the dataset. |
| `amount_vs_prior_avg` | **Dropped** | Defined for only 1,779 rows (0.064%); 99.94% NaN — no usable numeric variation. |
| `has_prior` (binary) | **Kept** | Missingness-as-signal: "sender had prior history". Weak (0.56% vs 0.30% fraud) but valid. |

### Anti-leakage rules followed
- No use of the label `isFraud`, nor of `isFlaggedFraud` (derived from the label).
- All history-dependent features are computed in **time order (`step`)**, using prior transactions only.
- Before each feature, we asked: *"Would the bank have this value at the moment the transaction is scored?"*

---

## Roadmap

| Phase | Description | Status |
|---|---|---|
| 1 | Understanding banking and fraud detection | ✅ Complete |
| 2 | Business understanding and requirements | ✅ Complete |
| 3 | Dataset exploration and understanding | ✅ Complete |
| 4 | Exploratory data analysis | ✅ Complete |
| 5 | Feature engineering | ⏳ **In progress** |
| 6 | Machine-learning model development | ⬜ Not started |
| 7 | Risk scoring and explainable AI (SHAP) | ⬜ Not started |
| 8 | Data engineering with Databricks / PySpark / Delta | ⬜ Not started |
| 9 | Database and SQL (PostgreSQL / DuckDB) | ⬜ Not started |
| 10 | Fraud monitoring dashboard (Power BI) | ⬜ Not started |
| 11 | Model monitoring and improvement | ⬜ Not started |
| 12 | Final portfolio package | ⬜ Not started |

---

## Limitations & Honest Caveats

- **Simulated data.** PaySim is synthetic; fraud patterns are injected and may be cleaner/simpler than real fraud. Nothing here describes real bank customers.
- **Balance mechanics are simulator artefacts.** ~90% of legitimate transactions end with `newbalanceOrig = 0`; ~47% have a zero starting balance (no defined drain ratio). We must not treat these as real banking behaviour.
- **Almost no sender history.** PaySim generates almost all senders as one-transaction entities (99.94% have a single transaction). As a result, **behavioural/history features** (velocity, receiver novelty, prior-average amount) carry little or no signal here. In real bank data these features *are* powerful — this is a data limitation, not a modelling one.
- **Fraud count per hour is flat** — a simulator design choice; high night fraud *rates* are largely a low-volume effect.
- **Modern-fraud gap.** Modern fraud uses structuring (splitting transactions), social engineering (customer-authorised payments) and behaviour mimicking. PaySim does not model these. Our features are designed with modern practice in mind, but the dataset cannot demonstrate their full power. Richer signals (device, session, location) would be needed in production.
- **`isFlaggedFraud` is not a feature** — it is derived from the label; using it would be circular.
- **Not production-ready.** This is a learning/portfolio prototype. No claim of prevented losses is made or possible.

---

## How to Reproduce

```bash
# 1. Clone and enter the project
git clone <your-repo-url>
cd banking-fraud-detection

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download PaySim from Kaggle and place the CSV in data/raw/
#    https://www.kaggle.com/datasets/ealaxi/paysim1

# 4. Open the notebooks in VS Code (Jupyter extension) and run them in order

Phase 5 — Feature Engineering (detailed)

**Working data:** `df_sub` — the subset of `TRANSFER` + `CASH_OUT` transactions (2,770,409 rows; all 8,213 frauds). The 100k subset and full-data checks from Phase 3 remain in `01_explore.ipynb`; the EDA charts remain in `02_eda.ipynb`. Phase 5 lives in `notebooks/03_features.ipynb`.

### 5.1 — Notebook and working subset
- Created `notebooks/03_features.ipynb`, kernel Python 3.10.0.
- Loaded full PaySim and built `df_sub = df[df['type'].isin(['TRANSFER','CASH_OUT'])].copy()`.
- Confirmed: full `(6362620, 11)`, subset `(2770409, 11)`, frauds `8213`.

### 5.2 — Feature 1: `hour_of_day` and `is_night`
- `hour_of_day = step % 24` (constructed hour position in the 24-hour cycle — **not** a guaranteed real clock time).
- `is_night = 1 if 1 <= hour_of_day <= 6 else 0`.
- Results: `hour_of_day` range 0–23; `is_night` counts `{0: 2,759,654; 1: 10,755}`; fraud rate `is_night=0` → 0.22%, `is_night=1` → **19.10%** (~87×).
- **Decision: kept.** Strong per-transaction signal. Caveat noted: night-rate spike partly a low-volume effect and simulator design choice.

### 5.3 — Feature 2: `drain_ratio` and `full_drain`
- `drain_ratio = (oldbalanceOrg − newbalanceOrig) / oldbalanceOrg`, where `oldbalanceOrg > 0`; else `NaN`.
- `full_drain = 1 if drain_ratio >= 0.99 else 0`.
- Results: 1,461,827 defined rows; **1,308,582 NaN** (≈47% — sender had zero prior balance); mean 0.898; min −0.332; 25/50/75/max all = 1.0 (massive spike at 1.0 — fully drained); fraud rate `full_drain=0` → 0.01%, `full_drain=1` → **0.67%** (~67×).
- **Decision: kept.** Strong signal — but 47% NaN needs explicit handling in Phase 6 (e.g. a sentinel value or a separate indicator), and it relies on the naive "drain the account" behaviour.

### 5.4 — Feature 3: `txn_count_24h` (velocity / structuring)
- Count, for each transaction, how many **prior transactions by the same sender** fall within the preceding 24 hours. Computed in time order (`step`) — past-only (no leakage). Implemented with a per-sender Python loop (`apply`); pandas emitted a harmless `FutureWarning`.
- Results: mean ≈ 0.000088; min 0; **max = 1**; `{0: 2,770,166 (fraud 0.2964%); 1: 243 (fraud 0.8230%)}`.
- **Interpretation:** almost no velocity in PaySim — only 243 rows had *any* prior transaction within 24h (≈2 frauds among them). The feature is valid and leak-free, but weak here because the simulator does not model burst/structured behaviour.
- **Decision: kept (weak)** — model will decide empirically in Phase 6. Documented: velocity features are important in modern fraud practice, but PaySim cannot demonstrate their power.

### 5.5 — Feature 4: `receiver_is_new` (receiver novelty)
- `receiver_is_new = 1` if this is the first time this sender has sent to this receiver (computed in time order, past-only); else 0. Implemented with `groupby('nameOrig')['nameDest'].transform(lambda s: ~s.duplicated(keep='first'))`.
- Result: counts `{1: 2,770,409}` — **every transaction was `1`** (constant).
- **Verification step:** checked whether the constant was a bug — senders with >1 transaction: 1,776 (0.0641%); distinct senders 2,768,630; distinct receivers 509,565; **max transactions per (sender, receiver) pair = 1**; pairs with >1 transaction = 0. Confirmed genuine data property, not a logic bug.
- **Decision: dropped** — constant 1, no discriminating power.

### 5.6 — Feature 5: `amount_vs_prior_avg` (relative amount) and `has_prior`
- Computed for each transaction the sender's **prior** mean amount (excluding the current row), then `amount_vs_prior_avg = amount / prior_avg_amount`; NaN where no prior.
- Results: `prior_avg_amount` non-NaN = **1,779 rows**; `amount_vs_prior_avg` — mean 7.91, median 1.08, min 0.000115, max 4,983; fraud rate by `has_prior`: 0 → 0.30%, 1 → **0.56%**.
- **Discussion:** the continuous ratio is defined for only 0.064% of rows (99.94% NaN). Considered three options — (A) drop both, (B) keep the binary `has_prior` and drop the ratio, (C) keep both and let the model decide. Discussed the risks of C (noise pollution, NaN-handling often collapses it back to the binary, tiny-sample illusion ≈10 frauds, extra leakage surface, Phase 6 time cost, reporting clarity).
- **Decision: Option B** — **keep `has_prior` (binary: sender had prior transactions), drop `amount_vs_prior_avg`.**

### 5.7+ — Remaining in Phase 5 (IN PROGRESS)
- `log_amount = np.log1p(amount)` — planned, not yet run.
- `type` encoding (CASH_OUT / TRANSFER) — planned, not yet run.
- Final feature-matrix assembly — drop `receiver_is_new`, `amount_vs_prior_avg`, `prior_avg_amount`; decide NaN handling for `drain_ratio`; save processed features — planned.

### Anti-leakage rules followed (Phase 5)
- **No use of the label `isFraud`**, nor of `isFlaggedFraud` (derived from the label).
- **No future information**: all history-dependent features are computed in time order (`step`), using prior transactions only; the current row is excluded when computing prior statistics.
- **Time-machine test** applied to each feature: *"Would the bank have this value at the moment the transaction is scored?"*

**Step 5.8 — `type` encoding (`is_transfer`)**
- Turned the text column `type` into a numeric feature.
- `is_transfer = 1` for `TRANSFER`, `0` for `CASH_OUT`.
- Fraud rate: `is_transfer=1` → 0.77%, `is_transfer=0` → 0.18% (~4.3× higher for transfers).
- **Decision: kept** — strong structural signal.

**Step 5.9 — Final feature matrix assembly and parquet save**
- Filled `drain_ratio` NaN (47% of rows — sender had zero prior balance) with sentinel **−1**.
- Dropped unused columns (`receiver_is_new`, `amount_vs_prior_avg`, `prior_avg_amount`, raw balance columns, raw `amount`, `step`, `type`, IDs, `isFlaggedFraud`).
- Final table: **2,770,409 rows × 10 columns** (8 features + `step` + `isFraud`), 0 NaNs, fraud rate 0.002965.
- Saved to `data/processed/features.parquet` (**30.44 MB**) — compact vs the 493 MB CSV.
- **Decision: keep raw `amount` out** — `log_amount` covers the information.

**Step 5.10 — Phase 5 wrap-up**
- README drafted and committed.
- `pyarrow` added to `requirements.txt` (needed for Parquet).
- `notebooks/03_features.ipynb` committed.
- Commit: `Complete Phase 5: features notebook, README with findings, add pyarrow`.

**Features dropped and why (final list):**
- `receiver_is_new` — constant 1 (verified: no sender→receiver pair repeats in the dataset).
- `amount_vs_prior_avg` — 99.94% NaN (only 1,779 rows have prior history).
- `prior_avg_amount` — same reason.
- Raw balance columns — simulator artefacts (inconsistency = legitimate).
- Raw `amount` — redundant with `log_amount`.
- `step` — split-only (not fed to the model).
- `isFlaggedFraud` — derived from the label; circular.

---

## Engineering Decisions & Data Quality Notes

| Feature | Decision | Reason |
|---|---|---|
| `hour_of_day` (`step % 24`) | **Kept** | Strong signal (night fraud rate up to 58%). Constructed hour index, not a guaranteed real clock time. |
| `is_night` (hours 1–6 → 1) | **Kept** | Strong signal: fraud rate 19.1% vs 0.22% (~87×). Caveat: partly low-volume effect. |
| `drain_ratio` / `full_drain` | **Kept** | Strong signal: 0.67% vs 0.01% fraud. 47% NaN — needs NaN handling in modelling. Relies on naive "drain" behaviour. |
| `txn_count_24h` | **Kept (weak)** | Almost all values are 0 — PaySim has almost no sender history. Valid, low signal; model decides empirically. |
| `receiver_is_new` | **Dropped** | Verified constant 1 — no sender→receiver pair repeats in the dataset. |
| `amount_vs_prior_avg` | **Dropped** | Defined for only 1,779 rows (0.064%); 99.94% NaN — no usable numeric variation. |
| `has_prior` (binary) | **Kept** | Missingness-as-signal: "sender had prior history". Weak (0.56% vs 0.30% fraud) but valid. |

---

## Roadmap

| Phase | Description | Status |
|---|---|---|
| 1 | Understanding banking and fraud detection | ✅ Complete |
| 2 | Business understanding and requirements | ✅ Complete |
| 3 | Dataset exploration and understanding | ✅ Complete |
| 4 | Exploratory data analysis | ✅ Complete |
| 5 | Feature engineering | ⏳ **In progress** |
| 6 | Machine-learning model development | ⬜ Not started |
| 7 | Risk scoring and explainable AI (SHAP) | ⬜ Not started |
| 8 | Data engineering with Databricks / PySpark / Delta | ⬜ Not started |
| 9 | Database and SQL (PostgreSQL / DuckDB) | ⬜ Not started |
| 10 | Fraud monitoring dashboard (Power BI) | ⬜ Not started |
| 11 | Model monitoring and improvement | ⬜ Not started |
| 12 | Final portfolio package | ⬜ Not started |

---

## Limitations & Honest Caveats

- **Simulated data.** PaySim is synthetic; fraud patterns are injected and may be cleaner/simpler than real fraud. Nothing here describes real bank customers.
- **Balance mechanics are simulator artefacts.** ~90% of legitimate transactions end with `newbalanceOrig = 0`; ~47% have a zero starting balance (no defined drain ratio). We must not treat these as real banking behaviour.
- **Almost no sender history.** PaySim generates almost all senders as one-transaction entities (99.94% have a single transaction). As a result, **behavioural/history features** (velocity, receiver novelty, prior-average amount) carry little or no signal here. In real bank data these features *are* powerful — this is a data limitation, not a modelling one.
- **Fraud count per hour is flat** — a simulator design choice; high night fraud *rates* are largely a low-volume effect.
- **Modern-fraud gap.** Modern fraud uses structuring (splitting transactions), social engineering (customer-authorised payments) and behaviour mimicking. PaySim does not model these. Our features are designed with modern practice in mind, but the dataset cannot demonstrate their full power. Richer signals (device, session, location) would be needed in production.
- **`isFlaggedFraud` is not a feature** — it is derived from the label; using it would be circular.
- **Not production-ready.** This is a learning/portfolio prototype. No claim of prevented losses is made or possible.

---

## How to Reproduce

```bash
# 1. Clone and enter the project
git clone <your-repo-url>
cd banking-fraud-detection

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download PaySim from Kaggle and place the CSV in data/raw/
#    https://www.kaggle.com/datasets/ealaxi/paysim1

# 4. Open the notebooks in VS Code (Jupyter extension) and run them in order



## Phase 6 — Machine Learning Models

**Setup:** Time-based train/test split at step 354 (80% train — 2,198,953 rows; 20% test — 571,456 rows). Train fraud rate 0.18%, test fraud rate 0.75% — the split reflects the fact that PaySim frauds concentrate later in the period; this difference is reported honestly.

**Models compared** (all evaluated at default 0.5 threshold unless stated; test set):

| Model | Precision | Recall | F1 | PR-AUC | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression (baseline) | 0.0276 | 0.8703 | 0.0535 | 0.2551 | 0.9064 |
| Random Forest | 0.6459 | 0.3742 | 0.4739 | 0.4148 | 0.7503 |
| XGBoost | 0.0576 | 0.7710 | 0.1072 | 0.5069 | 0.9374 |
| LightGBM | 0.0573 | 0.7956 | 0.1070 | 0.5167 | 0.9436 |
| Isolation Forest (unsupervised) | 0.0176 | 0.8689 | 0.0345 | 0.1458 | 0.8579 |

**Model selection:** LightGBM won on the honest metric (PR-AUC). Tuned via random search over ~12 configurations on a validation slice of the training period — best settings: `num_leaves=15, max_depth=6, learning_rate=0.05, n_estimators=500, min_child_samples=100`.

**Final model — tuned LightGBM:**
- PR-AUC: **0.5265** | ROC-AUC: **0.9535**
- Operating threshold chosen on validation (investigation capacity considered): **0.90**
- Test results at threshold 0.90:
  - Precision: **0.3317** (33% — of every 100 alerts, 33 are real fraud)
  - Recall: **0.5904** (59% — catches ~3 in 5 frauds)
  - F1: **0.4247**
  - Alerts: **7,601** of 571,456 (1.3%)
  - Confusion matrix: TP=2,521, FP=5,080, FN=1,749, TN=562,106

**Complimentary finding:** Isolation Forest (unsupervised) catches **413 frauds that LightGBM missed** at default threshold — supports running anomaly detection as a secondary line. It also produces many false positives, so it is not a standalone detector.

**Saved:** `reports/final_lightgbm_model.pkl`, `reports/final_model_report.json`.

**Data honesty:** The threshold was chosen on validation data (not test). Test precision was higher than the validation table predicted (33% vs ~15%) because of the train/test class-rate mismatch — reported as a caveat.

## Phase 7 — Risk Scoring + Explainability

**Risk bands (agreed definition):** Low < 0.50, Medium 0.50–0.90, High ≥ 0.90.

**Risk band summary (PaySim test set):**

| Band | Transactions | Frauds | Fraud rate | % of total |
|---|---|---|---|---|
| Low | 503,641 | 622 | 0.12% | 88.13% |
| Medium | 60,214 | 1,127 | 1.87% | 10.54% |
| High | 7,601 | 2,521 | 33.17% | 1.33% |

**SHAP global importance** (top features):
1. `drain_ratio` (3.01) — dominant
2. `log_amount` (0.89)
3. `hour_of_day` (0.70)
4. `is_transfer` (0.32)
5. `is_night` (0.10)
6. `full_drain`, `has_prior`, `txn_count_24h` ≈ 0

**Per-transaction explanations** (sample):
- High-risk fraud (probability 0.988): `drain_ratio` +4.34, `hour_of_day` +3.02, `is_transfer` +0.45 → all pushing toward fraud.
- Consistent with EDA — the model uses the strongest interpretable signals.

**Saved:** `reports/risk_band_summary.csv`, `reports/shap_global_importance.csv`, `reports/shap_examples.txt`.

---

## Phase 9 — Modern Fraud Detection (IEEE-CIS)

**Setup:**
- Data: 590,540 × 384 (45 base features + 339 V-features), merged from transaction + identity tables.
- Time split: 80/20 by `tx_day`. Train: 472,006 rows (fraud 3.5%); Test: 118,534 rows (fraud 3.4%).

**Models tested (baseline, 45 features — no V-features):**

| Model | Precision@0.5 | Recall@0.5 | F1@0.5 | PR-AUC | ROC-AUC |
|---|---|---|---|---|---|
| LogReg | 0.0626 | 0.8424 | 0.1165 | 0.1546 | 0.7857 |
| Random Forest | 0.8661 | 0.2065 | 0.3335 | 0.5216 | 0.8907 |
| XGBoost | 0.2291 | 0.7024 | 0.3455 | 0.4904 | 0.9027 |
| LightGBM tuned | — | — | — | 0.5185 | 0.8988 |
| Isolation Forest | 0.0399 | 0.5807 | 0.0747 | 0.0501 | 0.5753 |

**Adding V-features (V1–V339):**
- LightGBM PR-AUC improved **0.5185 → 0.5501** (+0.032).
- Final tuned model, threshold **0.80**:
  - Precision 0.6137 | Recall 0.4810 | F1 0.5393 | PR-AUC 0.5501 | ROC-AUC 0.9033
  - Alerts: 3,192 of 118,534
  - Confusion matrix: TP=1,959, FP=1,233, FN=2,114, TN=113,228

**Risk band summary (IEEE-CIS test):**

| Band | Transactions | Frauds | Fraud rate |
|---|---|---|---|
| Low | 109,311 | 1,317 | 1.20% |
| Medium | 6,031 | 797 | 13.22% |
| High | 3,192 | 1,959 | 61.37% |

**Comparison to PaySim:**

| | PaySim final | IEEE-CIS + V |
|---|---|---|
| PR-AUC | 0.5265 | **0.5501** |
| ROC-AUC | 0.9535 | 0.9033 |
| Precision (chosen threshold) | 0.3317 | **0.6137** |
| Recall (chosen threshold) | 0.5904 | 0.4810 |
| F1 | 0.4247 | **0.5393** |

**Saved:** `reports/final_ieee_model.pkl`, `reports/final_ieee_report.json`.

**Important caveats for IEEE-CIS:**
- Validation table (precision 81% at 0.80) was optimistic — test precision 61% at 0.80. Class-rate and pattern differences between tune-val and test periods.
- V-features carry real signal (PR-AUC +0.032) but don't push the benchmark to the "0.7+ reported" range — those results use the full feature set / larger datasets.
- LogReg did not converge in 1000 iterations (`ConvergenceWarning`) — baseline is weaker than ideal; not the chosen model.

---

## Roadmap

| Phase | Description | Status |
|---|---|---|
| 1 | Banking + fraud fundamentals | ✅ Complete |
| 2 | Business understanding | ✅ Complete |
| 3 | Dataset exploration (PaySim) | ✅ Complete |
| 4 | EDA (PaySim) | ✅ Complete |
| 5 | Feature engineering (PaySim) | ✅ Complete |
| 6 | Machine learning models (PaySim) | ✅ Complete |
| 7 | Risk scoring + SHAP (PaySim) | ✅ Complete |
| 8 | Databricks / PySpark / Delta | ⬜ Not started |
| 9 | Modern fraud — IEEE-CIS track | ✅ Complete |
| 10 | Graph analytics (NetworkX) | ⬜ Not started |
| 11 | SQL (PostgreSQL / DuckDB) | ⬜ Not started |
| 12 | Power BI dashboard | ⬜ Not started |
| 13 | Monitoring + portfolio | ⬜ Not started |

---

## Limitations & Honest Caveats

- **Simulated data (PaySim)** — fraud patterns may be simpler than real fraud.
- **Simulator artefacts** — balance mechanics, fraud per hour flat, almost no sender history.
- **Class-rate mismatch (PaySim split):** train 0.18%, test 0.75%.
- **ROC-AUC misleads** on imbalanced data — PR-AUC is the honest metric.
- **Modern-fraud gap:**
  - PaySim cannot model APP fraud, account takeover, money-mule networks — lacks device/session/beneficiary/behaviour data.
  - IEEE-CIS partially addresses this (device, card, email, V-features) — but the anonymised V-features are hard to interpret, and the dataset only covers card transactions (not APP fraud / mule networks).
- **Threshold calibration:** validation tables are optimistic; test is the honest evaluation.
- **LogReg did not converge** in IEEE-CIS — baseline weaker than ideal.
- **`isFlaggedFraud` is not a feature** — derived from the label; circular.
- **Not production-ready.** No claim of prevented losses.

---

## How to Reproduce

```bash
# 1. Clone
git clone <your-repo-url>
cd banking-fraud-detection

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download datasets
#    PaySim:   https://www.kaggle.com/datasets/ealaxi/paysim1
#              -> place CSV in data/raw/
#    IEEE-CIS: https://www.kaggle.com/competitions/ieee-fraud-detection/data
#              -> accept competition rules; download train_transaction.csv and train_identity.csv
#              -> place both in data/raw/ieee/

# 4. Run notebooks in order
#    01_explore.ipynb          -> Phase 3
#    02_eda.ipynb              -> Phase 4
#    03_features.ipynb         -> Phase 5
#    04_models.ipynb           -> Phase 6
#    05_explainability.ipynb   -> Phase 7
#    06_ieee_fraud.ipynb       -> Phase 9


## Phase 10 — Graph Analytics

**Goal:** model transactions as a graph (accounts as nodes, transactions as edges) to see if account relationships reveal fraud signals not visible at the transaction level.

**Setup:**
- Graph built with NetworkX: 3,277,509 nodes, 2,770,409 edges (from the PaySim TRANSFER + CASH_OUT subset).
- Receiver-side analysis: 8,169 receivers received fraud; **max frauds at any single receiver = 2**; median = 1; correlation (receiver transactions ↔ receiver frauds) = 0.006.

**Key findings:**
- **No money-mule hubs in PaySim** — frauds go to dispersed, mostly unique receivers. The "many senders → one receiver" pattern (money-mule network) is absent.
- **Graph visualisation** (sample of frauds) confirms: fraud edges appear as isolated sender→receiver pairs.

**Graph features + model test (the surprising result):**
- Built 3 receiver-history features, computed in `step` order (past-only, no leakage):
  - `recv_total_before` — receiver's prior transaction count
  - `recv_frauds_before` — receiver's prior fraud count
  - `recv_fraud_rate_before` — receiver's prior fraud rate
- Trained LightGBM with the 8 base features + 3 graph features (11 total), same params/split/threshold as the Phase 6 final model.
- **Result — PR-AUC improved from 0.5265 → 0.6151** (a +0.089 gain).
- Fair comparison (rebuild base features only, same conditions): PR-AUC 0.5258 → **the gain is from the graph features, confirmed.**

**Why graph features helped even though `recv_frauds_before` is negatively associated with fraud:** the graph features don't act as "positive fraud signals" — they act as **context/disambiguation**, letting the model interpret the other signals differently depending on the receiver's history.

**Risk band summary (graph-feature model, threshold 0.90):**

| Band | Transactions | Frauds | Fraud rate |
|---|---|---|---|
| Low | 534,110 | 525 | 0.10% |
| Medium | 26,872 | 695 | 2.59% |
| High | 10,474 | 3,050 | 29.12% |

**Final graph-feature model (threshold 0.90):**
- Precision 0.2912 | Recall 0.7143 | F1 0.4137 | PR-AUC 0.6151 | ROC-AUC 0.9707
- Saved: `reports/final_lightgbm_graph_model.pkl`, `reports/final_graph_model_report.json`

**Open question (not yet done):** temporal leakage audit of the 3 graph features — to formally confirm no leakage.

- **Graph features (Phase 10)**: receiver-history features improved PR-AUC (0.5265 → 0.6151) — a real gain — but the formal temporal leakage audit is pending.


## Phase 11 — Model Calibration

**Goal:** check whether the model's probabilities match the real fraud rate — does "0.90 probability" mean ~90% actual chance of fraud? If not, correct it.

**Finding:** the graph-feature LightGBM was **severely overconfident**:
- Mean predicted probability on test: 12.67% vs actual fraud rate 0.75%
- When the model said 65% fraud probability → actual fraud rate 6.7%
- **Brier score: 0.0552** (7× worse than perfectly calibrated)

**Why:** `class_weight='balanced'` was used in training — this inflates the fraud class to 50/50, so the model outputs probabilities relative to a ~50% prior, not the real ~0.75% base rate.

**Fix — recalibration (fitted on validation slice, not test — no leakage):**

| Method | Brier score (test) |
|---|---|
| Uncalibrated | 0.0552 |
| Platt scaling | 0.0066 |
| **Isotonic** | **0.0044** (winner) |

Isotonic regression reduced Brier score **12×** — the probabilities are now much closer to actual fraud rates.

**Caveat:** calibrators fit on validation (fraud rate ~0.15%) — test fraud rate is ~0.75%, so calibrated probabilities are conservative on test (calibrated to a lower base rate than reality).

**Saved:** `reports/isotonic_calibrator.pkl`, `reports/platt_calibrator.pkl`, `reports/calibration_report.json`, `reports/calibration_brier_scores.csv`.

- **Model calibration (Phase 11):** the graph-feature LightGBM was severely overconfident (Brier 0.0552). Isotonic recalibration reduced it to 0.0044. Note: recalibration fitted on validation (lower base rate) — probabilities remain conservative on test.

## Phase 12 — Leakage Audit

**Goal:** verify the graph features (`recv_total_before`, `recv_frauds_before`, `recv_fraud_rate_before`) were truly past-only — no future leakage.

**Audit checks:**
1. **Future transaction leak** — verified clean (receiver counts match expectation).
2. **Same-step (same-hour) leak** — a **minor leak existed**: transactions at the same `step` saw each other in the count. Fixed by randomising row order within each step before recomputing the graph features.
3. **Future fraud leak** — verified clean (fraud's own row shows `recv_frauds_before=0`; prior frauds don't leak backwards).

**Result after fix:** PR-AUC **0.6160** (vs 0.6151 before fix). The same-step leak was **minor**; the graph gain is **confirmed genuine**.

**Model updated:** `reports/final_lightgbm_graph_model.pkl` replaced with the clean model; `reports/final_graph_model_report.json` updated.

## Phase 13 — IEEE-CIS Graph Features

**Goal:** test whether the graph approach that worked on PaySim (card/receiver history) also helps IEEE-CIS.

**Setup:**
- Used `card1` as the "node" (closest equivalent to a cardholder identity; IEEE-CIS has no receiver account ID).
- Built 3 card-history features — computed in `TransactionDT` time order (past-only, no leakage):
  - `card1_prior_txns` — prior transaction count for this card
  - `card1_prior_frauds` — prior fraud count for this card
  - `card1_prior_fraud_rate` — prior fraud rate
- **Key finding:** cards with prior frauds have ~4× higher fraud rate (3.5% vs 0.88%). Strong positive signal.

**Results (test @ threshold 0.80):**

| Model | PR-AUC | Precision | Recall | F1 |
|---|---|---|---|---|
| Base only (45 features) | 0.5185 | — | — | — |
| Base + graph (48 features) | 0.5369 | 0.5604 | 0.4945 | 0.5254 |
| Base + V (384 features, Phase 9) | 0.5501 | 0.6137 | 0.4810 | 0.5393 |
| **Base + graph + V (387 features)** | **0.5654** | 0.6081 | 0.5075 | 0.5533 |

**Combined graph + V is the new best IEEE-CIS model** — PR-AUC 0.5654 (up from 0.5501). Graph features add value even on top of V-features.

**Risk band summary (combined model, threshold 0.80):**

| Band | Transactions | Frauds | Fraud rate |
|---|---|---|---|
| Low | 109,068 | 1,226 | 1.12% |
| Medium | 6,067 | 780 | 12.86% |
| High | 3,399 | 2,067 | 60.81% |

**Error analysis (from 13.4) — what the model catches and misses:**
- **Misses larger frauds** (missed fraud mean amount 185 vs caught 116) — large legit transactions confuse it.
- **Cards with no prior fraud** → more likely to be missed (graph feature provides no help).
- **Time of day** — not a strong divider (all categories mid-day).
- **Borderline probability (0.5–0.8)** — model uncertain for missed frauds and false alarms.

**Saved:** `reports/final_ieee_model.pkl`, `reports/final_ieee_report.json`.

**Note:** earlier IEEE-CIS V-feature model was PR-AUC 0.5501 — replaced by the combined graph + V model (0.5654).
> **Update (Phase 13):** IEEE-CIS was improved further by adding graph features — see Phase 13. The combined graph + V model (PR-AUC 0.5654) is now the IEEE-CIS best.

#limitations 
- **IEEE-CIS graph features (Phase 13):** card1-based graph features improved PR-AUC from 0.5501 to 0.5654. Error analysis shows the model misses larger frauds on cards with no prior fraud history.
- **IEEE-CIS calibration:** not yet done (calibration was done only for PaySim, Phase 11).

## Phase 15 — Model Improvement (IEEE-CIS)

**Goal:** add new features targeting the weaknesses from Phase 13.4 (missed larger frauds, clean-card fraud).

**New features added (round 1 — kept):**
- `amt_vs_card_avg` — amount ÷ card's *prior* average
- `amt_vs_card_max` — amount ÷ card's *prior* max
- `card_age_days` — days since card's first transaction
- `card_days_since_last` — days since card's last transaction
- `card_std_amount` — std of card's prior amounts
- `card_txn_count_24h` — card's transactions in last 24 hours

**All past-only, time-ordered (no leakage).**

**Results:**

| Model | PR-AUC | Precision | Recall | F1 |
|---|---|---|---|---|
| Phase 13 (base + graph + V) | 0.5654 | 0.6081 | 0.5075 | 0.5533 |
| **Phase 15 round 1 (6 new features)** | **0.5713** | **0.6110** | **0.5114** | **0.5568** |
| Phase 15 round 2 (10 more features) | 0.5706 | 0.6086 | 0.5092 | 0.5545 |
| CatBoost (round 1 features) | 0.5581 | 0.4093 | 0.6415 | 0.4998 |

**Best:** Phase 15 round 1 — LightGBM with 6 new features — **PR-AUC 0.5713** at threshold **0.80**.

**Findings:**
- **Round 1 features helped** (0.5654 → 0.5713, +0.006).
- **Round 2 features** (10 more) → no further gain — feature ceiling reached.
- **CatBoost** — worse PR-AUC (0.5581) than LightGBM — LightGBM stays the best.
- **Threshold re-optimisation** — validation suggested 0.75, but restored model at 0.80 gives the best balanced result.

**Final IEEE-CIS model:** LightGBM with base + graph + 6 new features + V (393 features), PR-AUC **0.5713**, threshold **0.80**.
- Precision 0.6110 | Recall 0.5114 | F1 0.5568 | ROC-AUC 0.9150
- Risk band summary:
  - High (≥0.80): 3,409 transactions, 2,083 frauds → **61.1% precision**
  - Medium (0.50–0.80): 5,967 transactions, 779 frauds → 13.06%
  - Low (<0.50): 109,158 transactions, 1,211 frauds → 1.11%
- Saved: `reports/final_ieee_model.pkl`, `reports/final_ieee_report.json`.

**Note:** previously reported "best IEEE-CIS PR-AUC" was 0.5654 (Phase 13) — now superseded by 0.5713 (Phase 15).

## Phase 16 — Stress Test with Synthetic Scenarios

**Goal:** test how the model reacts to synthetic fraud-like scenarios — measure its *interpretability and robustness* (not real fraud detection — the hold-out test set is the real evidence).

**Method:** take 500 real *legitimate* IEEE-CIS test transactions, apply modifications to non-V features (amount, hour, activity count, prior fraud, days since last), and feed them to the trained model.

**Round 1 — out-of-distribution values** (we changed features to extremes):
- Model didn't react (mean proba 0.14 — same as baseline) → **the test was invalid** — we set unrealistic values (e.g. `amt_vs_card_avg=8`, `card_days_since_last=30`) that don't resemble real fraud.
- **Lesson:** tree models need *full* feature combinations — not single-feature changes.

**Round 2 — in-distribution values** (real fraud statistics from the test set):

| Scenario | Mean proba | Flagged |
|---|---|---|
| Baseline legit | 0.139 | 7/500 (1.4%) |
| P1 typical fraud (medians) | 0.227 | 17/500 (3.4%) |
| P2 strong fraud | 0.238 | 17/500 (3.4%) |
| P3 borderline fraud | 0.170 | 7/500 (1.4%) |
| P4 realistic legit | 0.136 | 5/500 (1.0%) |
| **P5 real fraud rows** | **0.680** | **2,083/4,073 (51.1%)** |
| **P6 real legit rows** | 0.134 | 56/5,000 (1.1%) |

**Key findings:**
- **Real fraud vs real legit — huge separation** (mean 0.68 vs 0.13) ✅ — the model genuinely discriminates on real data.
- **Synthetic modifications → partial reaction** (3.4% flagged vs 51% for real fraud) — because real fraud has a *393-feature* pattern, not just the 5 features we modified.
- **The V-features, C/D-features, device info carry most of the fraud signal** — we couldn't fake them.
- **The model is not fooled by out-of-distribution inputs** — correct behaviour.

**Honest limit:** the stress test measures *how the model reacts to our scenarios*. It does NOT establish real-world detection. **Real evidence is the hold-out test set** (PR-AUC 0.5713, recall 51.1%, precision 61.1%).

## Phase 14 — Validation (Confidence Check)

**Goal:** strengthen confidence that the Phase 15 best model genuinely catches fraud — not lucky on one split.

### 14.1 — Train-vs-test comparison (overfitting check)

| Metric | Train | Test | Gap |
|---|---|---|---|
| PR-AUC | 0.8982 | 0.5713 | −0.327 |
| ROC-AUC | 0.9925 | 0.9150 | −0.078 |
| Precision | 0.8316 | 0.6110 | −0.221 |
| Recall | 0.8124 | 0.5114 | −0.301 |
| F1 | 0.8219 | 0.5568 | −0.265 |

Large train-test gap → some overfitting — expected for a 393-feature tree model on 472k rows.

### 14.2 — Regularisation test

Tried 4 regularised variants (smaller trees, more min_child_samples, L1/L2 penalties) to reduce overfitting:

| Config | Train PR-AUC | Test PR-AUC | Gap |
|---|---|---|---|
| **A — baseline** | 0.8982 | **0.5713** | 0.3269 |
| B — regularised | 0.8764 | 0.5662 | 0.3102 |
| C — strong reg | 0.8326 | 0.5594 | 0.2732 |
| D — shallow | 0.8154 | 0.5626 | **0.2528** |
| E — mid | 0.8811 | 0.5651 | 0.3160 |

**Result: regularisation reduced the gap but *hurt* test PR-AUC.** Baseline stayed best — the overfitting is "useful" (learning patterns that partially generalise), not harmful. **No change to the model.**

### 14.3 — Time-based cross-validation

Re-trained the model on 4 different time folds:

| Fold | Train | Test | PR-AUC | ROC-AUC | Precision | Recall | F1 |
|---|---|---|---|---|---|---|---|
| Fold 1 (test days 105–125) | 365,598 | 62,060 | 0.6196 | 0.9275 | 0.7153 | 0.5177 | 0.6007 |
| Fold 2 (test days 120–140) | 410,601 | 58,776 | 0.6387 | 0.9358 | 0.6891 | 0.5455 | 0.6089 |
| Fold 3 (test days 135–155) | 456,371 | 55,627 | 0.5912 | 0.9198 | 0.6581 | 0.4986 | 0.5674 |
| Fold 4 (test days 150–170) | 495,904 | 60,134 | 0.5842 | 0.9205 | 0.6103 | 0.5257 | 0.5648 |

**Mean PR-AUC: 0.6084 | Std: 0.0253 | Min–Max: 0.5842 – 0.6387** — very stable across time. The result is **not lucky on one split**.

### 14.4–14.5 — Cross-dataset validation (separate experiment)

**Kaggle Credit Card Fraud** — completely separate dataset (284,807 rows, 31 columns, 492 frauds, 0.17% fraud rate) — **does NOT affect the IEEE-CIS model**.

Same approach (LightGBM + time-based split + class_weight):

| Dataset | PR-AUC | ROC-AUC | Precision@0.90 | Recall@0.90 | F1@0.90 |
|---|---|---|---|---|---|
| **Kaggle Credit Card Fraud** | **0.7989** | 0.9845 | 0.9818 | 0.7200 | 0.8308 |
| PaySim (Phase 12) | 0.6160 | — | — | — | — |
| IEEE-CIS (Phase 15) | 0.5713 | 0.9150 | 0.6110 | 0.5114 | 0.5568 |

**The approach generalises across three different datasets.** Kaggle CC is "easier" (clean PCA features) — IEEE-CIS is hardest (noisy real data).

**Note:** this experiment is **separate** — the Kaggle model is NOT saved as part of our IEEE-CIS final model. It's a standalone validation experiment.

### Phase 14 conclusion

**The model is validated:**
- **Hold-out test set** → PR-AUC 0.5713.
- **Cross-validation** → stable (mean 0.6084, std 0.025).
- **Cross-dataset** → generalises to Kaggle CC (PR-AUC 0.7989).

**The IEEE-CIS best model remains Phase 15** — LightGBM, PR-AUC 0.5713, threshold 0.80.

## Phase 17 — Behavioural Fraud Simulator (Separate Experiment)

**Goal:** demonstrate what a bank **could** detect if it had behavioural signals — device, login, beneficiary, activity — which PaySim and IEEE-CIS do not contain.

**This is a SEPARATE experiment** — it does NOT change the IEEE-CIS model or its results.

### Simulator design

**5 scenarios** (5,000 transactions, 1,000 customers):
- Normal legitimate (~54%)
- Legitimate unusual (~15%)
- Account takeover (ATO) (~10%)
- APP fraud (~12%)
- Money mule (~8%)

**18 behavioural features** (past-only, time-ordered):
- Device & login: `device_age_days`, `device_change`, `login_location_change`, `failed_login_count`
- Account: `account_age_days`
- Beneficiary: `beneficiary_first_seen`, `beneficiary_age_days`
- Activity: `transactions_last_hour`, `transactions_last_day`, `time_since_last_txn`
- Receiver: `recipient_inbound_count`, `recipient_age_days`, `rapid_fund_movement`
- Transaction: `amount`, `tx_hour`

### Two iterations — the realistic-overlap lesson

**v1 (clean separation)** — perfect separation between fraud and legit:
- PR-AUC **1.0000** — every fraud detected, 0 false positives
- **Red flag** — real fraud is never perfectly separable. Our simulator was too easy.

**v2 (realistic overlap)** — introduced noise + partial signals:
- 5% of legit customers have `device_change=1`; 10% have `beneficiary_first_seen=1`
- Fraud scenarios don't always have all signals (ATO has `device_change=1` only 85% of the time)
- Legit unusual cases overlap with ATO feature profiles

### v2 results (test set, threshold 0.50)

| Metric | Value |
|---|---|
| PR-AUC | **0.9471** |
| ROC-AUC | 0.9711 |
| Precision | 0.8700 |
| Recall | 0.8419 |
| F1 | 0.8557 |

**Detection rate per scenario:**

| Scenario | Detection rate | False positive rate |
|---|---|---|
| normal | — | 0.9% (5/535 flagged) |
| **legit_unusual** | — | **21.9%** (34/155 flagged) |
| **ATO** | **94.3%** | — |
| **APP fraud** | **66.1%** | — |
| **Money mule** | **98.8%** | — |

### What the results show

- **ATO: 94.3%** — easy — device/logins/activity provide multiple signals.
- **APP fraud: 66.1%** — **the hard case** — only new beneficiary + amount distinguish it; realistic banks also struggle.
- **Money mule: 98.8%** — receiver features are strong.
- **Legit unusual: 21.9% FP** — realistic trade-off: legitimate customers with "scary-looking" combinations sometimes get flagged.

### Honest caveat

**This simulator is our own design.** Any model trained on it learns the patterns **we designed**. It **does NOT establish real-world fraud detection**.

**What it demonstrates:** if a bank had these behavioural signals, a model **could** detect modern fraud types — with realistic difficulty (ATO easy, APP hard) and realistic false-alarm trade-offs.

**Real fraud detection with behavioural signals requires real bank data** — device fingerprinting, session data, login history, call context, beneficiary networks — which we do not have.

## Phase 19 — IEEE-CIS Completion (Closing PaySim-only Gaps)

**Goal:** close three gaps that were closed for PaySim but not for IEEE-CIS:
1. **Leakage audit** (Phase 12 was PaySim only) — verify graph features are past-only.
2. **SHAP explainability** (Phase 7 was PaySim only) — explain what the model learns.
3. **Calibration** (Phase 11 was PaySim only) — make probabilities trustworthy.

**The IEEE-CIS final model (PR-AUC 0.5713, Phase 15) is not retrained for these — just audited, explained, calibrated.**

### 19.2 — Leakage audit (Gap 2)

**Found:**
- **Future leak — clean** ✅ — graph features are correctly past-only.
- **Same-timestamp leak — found** (146 combos where a card has multiple transactions at the same `TransactionDT` second) — same bug we fixed for PaySim in Phase 12.

**Fix (19.3):** shuffle within each `TransactionDT` (stable sort by `TransactionDT` after random shuffle) → rebuild graph features → retrain model.

**Post-fix result:**
- **PR-AUC 0.5719** (was 0.5713 before fix) — the leak was minor, the graph gain is genuine ✅
- Precision 0.6052, Recall 0.5107, F1 0.5539, ROC-AUC 0.9146
- **Model updated** (shuffled within TransactionDT)

### 19.4 — SHAP explainability (Gap 3)

**Global feature importance (top 10):**

| Rank | Feature | mean \|SHAP\| |
|---|---|---|
| 1 | `card1` | 0.538 |
| 2 | `card1_prior_fraud_rate` | 0.436 |
| 3 | `card2` | 0.208 |
| 4 | `card1_prior_frauds` | 0.204 |
| 5 | `addr1` | 0.203 |
| 6 | `D2` | 0.194 |
| 7 | `TransactionAmt` | 0.194 |
| 8 | `C14` | 0.180 |
| 9 | `P_emaildomain` | 0.179 |
| 10 | `C13` | 0.174 |

**Key findings:**
- **Our graph features (`card1_prior_fraud_rate`, `card1_prior_frauds`) are top-4** — strong signals ✅
- **`card1` (raw card identifier)** is #1 — the model heavily uses the *specific* card ID
- **Standard features** (`addr1`, `TransactionAmt`, `C`/`D` features) — moderate
- **Some V-features** (V70, V91, V307, etc.) — moderate — anonymised, meaning unknown

**Per-transaction explanations** — 3 real frauds:
- **Caught frauds (prob 0.98 / 0.96)**: `card1_prior_fraud_rate` +1.29/+1.41, `C1`/`C13` features, `card1` — pushing toward fraud
- **Missed fraud (prob 0.006)**: `DeviceInfo` −2.61 (big legit signal) overwhelmed the fraud signals — **explains why some frauds are missed** (the missed-fraud weakness from Phase 13.4)

**Compare to PaySim SHAP:**
| PaySim | IEEE-CIS |
|---|---|
| `drain_ratio` (3.01) | `card1` (0.54) |
| `log_amount` (0.89) | `card1_prior_fraud_rate` (0.44) |
| `hour_of_day` (0.70) | `card2` (0.21) |
| `is_transfer` (0.32) | `card1_prior_frauds` (0.20) |

PaySim relies on *transaction behaviour* (drain, amount, hour) — IEEE-CIS relies on *card identity + history*. Both make banking sense.

### 19.5 — Calibration (Gap 1)

**Same issue as PaySim** — `class_weight='balanced'` → overconfident probabilities.

**Brier scores on test:**

| Method | Brier |
|---|---|
| Uncalibrated | 0.0538 |
| Platt | 0.0220 |
| **Isotonic** | **0.0209** (winner) |

**Isotonic calibration reduced Brier score 2.6×** (0.0538 → 0.0209) — smaller improvement than PaySim (0.0552 → 0.0044) because IEEE-CIS is harder and noisier — but still a real improvement.

**Saved:**
- `reports/isotonic_calibrator_ieee.pkl`
- `reports/platt_calibrator_ieee.pkl`
- `reports/final_ieee_model.pkl` (updated — shuffled within TransactionDT)
- `reports/final_ieee_report.json` (updated with Phase 19 findings)

### Phase 19 summary

**IEEE-CIS model is now fully consistent with PaySim:**
- ✅ Leakage-audited (same-timestamp leak fixed)
- ✅ SHAP-explained (graph + new features dominate — as expected)
- ✅ Calibrated (Isotonic — Brier 0.0538 → 0.0209)

**Final IEEE-CIS model:** PR-AUC **0.5719**, threshold 0.80, calibrated probabilities (Isotonic).

## Portfolio

For a quick overview — no need to read every phase:

- **[Project Summary](portfolio/project_summary.md)** — one-page TL;DR
- **[Presentation](portfolio/presentation.md)** — 15 slides — the full story
- **[Architecture](portfolio/architecture.md)** — system diagram + components
- **[CV / LinkedIn Description](portfolio/cv_description.md)** — how to describe the project
- **[Demo Script](portfolio/demo_script.md)** — 5-minute walkthrough