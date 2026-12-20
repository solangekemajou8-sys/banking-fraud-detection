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



