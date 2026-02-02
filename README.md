# NYC LoadWatch ⚡  
**Monthly ZIP-level electricity demand forecasting + peak-risk scoring (NY)**

This project builds a small forecasting and “peak risk” system for electricity demand using public Utility Energy Registry (UER) data. The work is implemented in the notebook:

- **`NYC_LoadWatch.ipynb`**


## 1) Problem Statement

Utilities and city planners often need to answer:

1. **Forecasting:**  
   *How much electricity will a ZIP code consume next month?*

2. **Peak Risk:**  
   *Which ZIP codes are at higher risk of extreme (unusually high) demand next month?*

NYC LoadWatch addresses these questions by training:
- a **global forecasting model** across ZIP codes, and  
- a **peak-risk classifier** (probability of extreme demand).


## 2) Data Source

The notebook pulls ZIP-level monthly energy usage from **Open Data NY (Socrata)**:

- Dataset: Utility Energy Registry Monthly ZIP Code Energy Use (Beginning 2021)
- API endpoint pattern: `https://data.ny.gov/resource/...`
- Querying is done via **SoQL filters** and URL encoding (to avoid default row limits and retrieve electricity rows only).

### Key fields used
- `zip_code` → ZIP code
- `year`, `month` → time index
- `value`, `unit` → consumption measure
- Electricity rows are filtered via: `unit in ('kwh', 'mwh')`

### Normalized schema created in the notebook
After cleaning, the notebook standardizes to:
- `zip`
- `date` (month start)
- `kwh` (monthly consumption)

Also derived:
- `avg_kwh_day = kwh / days_in_month` (optional interpretability)



## 3) Data Cleaning & Quality Handling

The notebook includes important real-world cleaning steps:

- **Type coercion:** numeric parsing for year/month/value
- **Unit normalization:** converts `mwh → kwh`
- **Corrections/adjustments:** removes nonphysical values  
  (negative/zero kWh rows appear due to accounting adjustments)

Example outcome:
- Hundreds of rows can be removed where `kwh <= 0` (correction entries)

This is necessary because log-transforms and physical demand interpretation require `kwh > 0`.



## 4) Modeling Approach

### Why a global model?
Per-ZIP modeling yields very small training sets (often ~24 months, and fewer after feature windows).  
To increase sample size and stability, the notebook trains a **global model across ZIPs**, using:
- ZIP identity encoded as `zip_hash` (stable bucketed numeric proxy)
- shared seasonal patterns across ZIPs



## 5) Feature Engineering

Because the data is **monthly**, features are monthly-appropriate:

**Calendar**
- `month` (seasonality)

**Lag features** (per ZIP)
- `lag_1`, `lag_3`, `lag_6`, `lag_12`

**Rolling means** (per ZIP)
- `roll_3`, `roll_6`, `roll_12`

These features capture:
- recent momentum
- seasonal recurrence (12-month lag)
- medium-term trends (rolling averages)



## 6) Forecasting Model

### Model
- **ElasticNet regression** (linear model with regularization)
- Input features are standardized via `StandardScaler`
- Target `kwh` is log-transformed using:
  - `log1p` during training
  - `expm1` when predicting

This improves stability because consumption magnitudes are large and skewed.

### Train/test split
- Time-based split by month (no shuffling)  
- Hold out the most recent ~20% of months as test

### Evaluation
- MAE (Mean Absolute Error)
- MAE normalized by mean demand (relative error)



## 7) Peak Risk (Extreme Demand Detection)

### Peak definition (per ZIP)
Peaks are defined as **extreme-demand months** relative to that ZIP’s historical demand.

- Threshold computed from **training window only** (to avoid leakage)
- Default: **P85** (85th percentile)  
  (P95 can be too sparse in monthly datasets)

Label:
- `is_peak = (kwh >= threshold_zip)`

### Model
- **RandomForestClassifier**
- Handles non-linear relationships between lags/rollings and peak likelihood
- Uses `class_weight="balanced"` for imbalance

### Metrics (reported carefully)
- Train ROC-AUC + Precision/Recall/F1
- Test ROC-AUC only when both classes exist in the test window  
  (some test windows may contain zero peaks, making ROC-AUC undefined)

This is framed as a **risk score** rather than a deterministic yes/no predictor.



## 8) Visual Outputs in the Notebook

The notebook generates several plots to validate model behavior:

### EDA
- Distribution of months available per ZIP
- Monthly consumption curve for a representative ZIP

### Forecast validation
- Scatter plot: predicted vs actual (test set)
- Time-series plot: predicted vs actual for a demo ZIP in the test window

### Peak risk
- Peak probability over time for a demo ZIP
- Bar chart: top 10 ZIPs by average peak-risk probability (test window)

These graphs support interpretability and are suitable for demoing the system.



## 9) Outcomes Summary

The notebook produces:
- A cleaned monthly dataset of electricity usage per ZIP
- A trained **global forecasting model** for monthly ZIP demand
- A trained **peak-risk classifier** outputting probabilities
- A ranking of ZIP codes by extreme-demand risk in the evaluation window
- Plots demonstrating seasonality capture and risk scoring



## 10) Limitations & Next Steps

### Limitations
- Data is **monthly**, not hourly; the project does not model intraday peaks.
- Weather, economic, and building-stock features are not included.
- UER data can include billing adjustments and noise.




## How to Run
Open and run the notebook in Google Colab:

1. Install dependencies (first cell)
2. Run cells top-to-bottom
3. Review plots + printed metrics


