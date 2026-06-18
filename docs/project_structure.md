# Project Structure and Pipeline Documentation

This document explains the full data mining pipeline — what each stage does, what goes in, and what comes out.

---

## Data Sources

| # | Source | Kaggle Link | Files |
|---|---|---|---|
| 1 | Met Éireann — 24 synoptic stations | [Hourly Weather Data in Ireland](https://www.kaggle.com/datasets/dariasvasileva/hourly-weather-data-in-ireland-from-24-stations) | 24 station CSVs |
| 2 | EirGrid — Smart Grid Dashboard | [Ireland Electricity Data](https://www.kaggle.com/datasets/gamalielkan/ireland-electricity-data) | 5 Excel files |
| 2 | ENTSO-E — SEM Day-Ahead Prices | [Ireland Electricity Data](https://www.kaggle.com/datasets/gamalielkan/ireland-electricity-data) | Ireland.csv |

All 30 files are uploaded manually in Cell 2 of the notebook. See `data/README.md` for the full download checklist.

---

## CRISP-DM Pipeline Overview

```
Raw Data (3 sources — 30 files total)
        │
        ▼
   Cell 2 — Upload all 30 files via Colab file picker
        │    (24 weather CSVs + 5 EirGrid Excels + Ireland.csv)
        │
        ▼
   Cell 3 — Load 24 weather station CSVs
            Filter to Oct 2018+
            Average across all stations → wx_nat (national hourly index)
        │
        ▼
   Cell 4 — Load 5 EirGrid Excel files
            Stack into one timeline
            Reconstruct AI columns for 2018–2021 (IE + NI components)
            Aggregate 15-min → hourly → sys_h
        │
        ▼
   Cell 5 — Load Ireland.csv (SEM prices)
            Parse UTC datetime, filter to 2018+
            → pr (prices dataframe)
        │
        ▼
   Cell 6 — Dataset Overview
            Shape, period, missing values, descriptive statistics
        │
        ▼
   Cell 7 — Feature Engineering
            Time features: hr, dow, mon, wknd
            Lag features: p_lag1, p_lag24, d_lag24
            → df_f (final feature dataset, ~29,208 rows)
        │
        ▼
   Cell 8 — Evaluation Helper Functions
            get_metrics(), eval_model(), conf_int()
            Reusable across all models
        │
        ▼
   Cells 9–12 — Exploratory Data Analysis (EDA)
                Fig: Demand vs Temperature (r = -0.188)
                Fig: Price vs Wind Speed — merit order effect (r = -0.136)
                Fig: Hourly price and demand patterns
                Fig: Monthly price time series 2018–2022
        │
        ▼
   Cell 12 — Define Feature Sets, Train/Test Split (80/20), Baselines
             feats_d: temp, hr, dow, mon, wknd, d_lag24
             feats_p: temp, wdsp, AI Demand, AI Wind Generation,
                      SNSP, hr, dow, mon, wknd, p_lag1, p_lag24
        │
        ▼
   Cell 13 — Train All Four Algorithms per Target
             Linear Regression, Random Forest (n=100), XGBoost (n=100)
             → lr_d, rf_d, xgb_d  (demand models)
             → lr_p, rf_p, xgb_p  (price models)
        │
        ▼
   Cell 14 — Model Comparison Chart
             MAE bar chart: all 4 algorithms, both targets
        │
        ▼
   Cells 15–16 — Full Demand Model Evaluation (rf_d)
                 MAE 89.26 MW · RMSE 135.17 MW · R² 0.9750 · MAPE 2.08%
                 3-panel figure: actual vs predicted + residuals + CV MAE per fold
        │
        ▼
   Cells 17–18 — Full Price Model Evaluation (rf_p)
                 MAE 6.13 EUR/MWhe · RMSE 11.49 · R² 0.9719 · MAPE 27.79%
                 3-panel figure: actual vs predicted + residuals + CV MAE per fold
        │
        ▼
   Cell 19 — Feature Importance (rf_p)
             p_lag1 dominates at 94.5%
             Bar chart + CSV saved
        │
        ▼
   Cell 20 — Weather Ablation Study
             rf_p trained with vs without weather features (temp, wdsp)
             MAE: 6.14 → 6.13 EUR/MWhe (small but consistent improvement)
        │
        ▼
   Cell 21 — K-Means Clustering (k=3)
             Features: price, wind generation, demand, hour of day
             3 regimes: Low-Price/High-Wind · Mid-Price · High-Price/Low-Wind
        │
        ▼
   Cell 22 — Final Model Summary Table
             All algorithms, both targets, baseline comparison
        │
        ▼
   Cell 23 — Conclusion Analysis (printed statistics)
             Time-of-day effect
             Temperature band → demand and price table
             Wind speed band → generation and price table
             Top/bottom 10% price hour conditions
        │
        ▼
   Cell 24 — Weather-Price Conclusion Chart (4 panels)
             A: Price by temperature band
             B: Price by wind speed band
             C: Hour-of-day distribution of extreme price hours
             D: SNSP vs price coloured by wind speed

```

---

## Feature Descriptions

### Time Features (Cell 7)

| Feature | Type | Range | Notes |
|---|---|---|---|
| `hr` | integer | 0–23 | Hour of day in UTC |
| `dow` | integer | 0–6 | Day of week (0=Monday) |
| `mon` | integer | 1–12 | Month number |
| `wknd` | binary | 0 or 1 | 1 if Saturday or Sunday |

### Lag Features (Cell 7)

| Feature | What it captures |
|---|---|
| `p_lag1` | SEM price one hour ago — captures short-term market memory |
| `p_lag24` | SEM price 24 hours ago at the same hour — captures daily cycle |
| `d_lag24` | AI Demand 24 hours ago — captures daily demand pattern |

### Weather Features (wx_nat — 24-station national average)

| Feature | Units | Notes |
|---|---|---|
| `temp` | °C | National average temperature |
| `wdsp` | knots | National average wind speed |
| `rain` | mm | National average rainfall |
| `rhum` | % | Relative humidity |
| `msl` | hPa | Mean sea level pressure |
| `dewpt` | °C | Dew point temperature |
| `vappr` | hPa | Vapour pressure |

### Grid Features (EirGrid sys_h)

| Feature | Units | Notes |
|---|---|---|
| `AI Demand` | MW | All-Island electricity demand (IE + NI) |
| `AI Wind Generation` | MW | All-Island wind output |
| `AI Solar Generation` | MW | All-Island solar output |
| `SNSP` | % | System Non-Synchronous Penetration |

---

## Model Details

### Demand Model (rf_d)

- **Algorithm:** RandomForestRegressor
- **Features:** `temp`, `hr`, `dow`, `mon`, `wknd`, `d_lag24`
- **Target:** `AI Demand` (MW)
- **Hyperparameters:** n_estimators=100, random_state=42, n_jobs=-1
- **Test MAE:** 89.26 MW · **R²:** 0.9750 · **5-fold CV MAE:** 90.01 MW [88.20, 91.81]

### Price Model (rf_p)

- **Algorithm:** RandomForestRegressor
- **Features:** `temp`, `wdsp`, `AI Demand`, `AI Wind Generation`, `SNSP`, `hr`, `dow`, `mon`, `wknd`, `p_lag1`, `p_lag24`
- **Target:** `Price (EUR/MWhe)`
- **Hyperparameters:** n_estimators=100, random_state=42, n_jobs=-1
- **Test MAE:** 6.13 EUR/MWhe · **R²:** 0.9719 · **5-fold CV MAE:** 6.29 EUR/MWhe [6.13, 6.46]

---

## Output Files

| File | Description |
|---|---|
| `price_feature_importance.csv` | Feature importance scores from rf_p |
| `fig_demand_vs_temp.png` | EDA: demand vs temperature scatter |
| `fig_price_vs_wind.png` | EDA: price vs wind speed (merit order) |
| `fig_hourly_patterns.png` | Intra-day price and demand bar charts |
| `fig_price_timeseries.png` | Monthly price series 2018–2022 |
| `fig_model_comparison.png` | 4-algorithm MAE comparison |
| `fig_demand_eval.png` | rf_d: actual vs predicted + residuals + CV fold chart |
| `fig_price_eval.png` | rf_p: actual vs predicted + residuals + CV fold chart |
| `fig_feature_importance.png` | Top feature importances from rf_p |
| `fig_weather_ablation.png` | Price MAE with vs without weather features |
| `fig_clustering.png` | K-Means price regime clusters |
| `fig_weather_price_conclusion.png` | 4-panel weather and time conditions summary |

---

## Key Terminology

**SEM** — Single Electricity Market. The all-island electricity market covering Republic of Ireland and Northern Ireland, operated by EirGrid and SONI.

**AI (All-Island)** — Combined total for IE + NI. For 2018–2021 files, reconstructed by summing the IE and NI component columns.

**SNSP** — System Non-Synchronous Penetration. % of generation from non-synchronous sources (wind, solar, HVDC). Ireland has some of the highest SNSP levels in the world.

**Merit Order Effect** — Cheap wind generation (near-zero marginal cost) displaces expensive gas plant, lowering the market-clearing price. Confirmed empirically in this study.

**wx_nat** — National weather index: per-hour average of temperature, wind speed, rainfall, humidity, pressure, dew point, and vapour pressure across all 24 Met Éireann stations.

**p_lag1** — The most powerful price predictor. Electricity prices exhibit strong autocorrelation — the single best predictor of this hour's price is last hour's price.
