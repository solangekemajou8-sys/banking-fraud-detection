# Data Dictionary — PaySim Mobile Money Dataset

**Dataset:** PaySim (simulated mobile-money transactions)
**Source:** https://www.kaggle.com/datasets/ealaxi/paysim1
**File:** `PS_20174392719_1491204439457_log.csv`
**Rows:** 6,362,620
**Columns:** 11 (original) + derived exploration columns (not part of the raw file)
**Nature of data:** SIMULATED — not real customer data. Fraud was injected by the simulator.

## Columns

| Column | Type | Banking meaning |
|---|---|---|
| `step` | int64 | Time unit; 1 step = 1 hour over a simulated 30-day period (~720 steps). Not a timestamp. |
| `type` | object | Transaction type: `CASH_IN`, `CASH_OUT`, `DEBIT`, `PAYMENT`, `TRANSFER`. |
| `amount` | float64 | Amount of money moved. |
| `nameOrig` | object | Sender (originator) account ID. Starts with `C` (customer). |
| `oldbalanceOrg` | float64 | Sender's account balance before the transaction. |
| `newbalanceOrig` | float64 | Sender's account balance after the transaction. |
| `nameDest` | object | Receiver (destination) account ID. Starts with `C` (customer) or `M` (merchant). |
| `oldbalanceDest` | float64 | Receiver's balance before the transaction. |
| `newbalanceDest` | float64 | Receiver's balance after the transaction. |
| `isFraud` | int64 | Target label: 1 = fraudulent, 0 = legitimate. |
| `isFlaggedFraud` | int64 | The simulator's built-in rule flag (flags transfers > 200,000). Baseline only — NOT a model feature. |

## Verified facts (from Phase 3 exploration)

- **Missing values:** 0 in every column.
- **Duplicate rows:** 0.
- **Fraud rate:** 8,213 / 6,362,620 = **0.129%** (extreme class imbalance).
- **Fraud by type:** fraud occurs ONLY in `TRANSFER` (4,097) and `CASH_OUT` (4,116). `PAYMENT`, `CASH_IN`, `DEBIT` have zero fraud.
- **Fraud rate within type:** TRANSFER ≈ 0.775%, CASH_OUT ≈ 0.184%.
- **isFlaggedFraud baseline:** flagged 16 transactions, all 16 fraud; missed 8,197 frauds. Recall ≈ 0.2%.
- **Amount:** heavily right-skewed overall (mean 179,861 vs median 74,871). TRANSFER has by far the largest amounts (mean ~910,647, max 92,445,516).
- **Balance consistency:** 79.63% of transactions have `oldbalanceOrg − newbalanceOrig ≠ amount`. This is a simulator artefact (many legitimate accounts show `newbalanceOrig = 0`). Fraud is mostly "consistent" (8,168 of 8,213). Do NOT treat inconsistency as a fraud signal.
- **Receiver prefix:** all frauds go to customer (`C`) receivers; zero frauds to merchants (`M`). `M` receivers correspond exactly to `PAYMENT` transactions.

## Limitations (to carry into README)

- Simulated data — patterns may be cleaner than real fraud; not real customer data.
- Balance mechanics reflect simulator design, not real banking.
- Fraud labels are injected, not confirmed through investigation.
- `isFlaggedFraud` must not be used as a feature (circular: it is the simulator's rule).