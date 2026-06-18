# Weather-Driven Modelling and Analysis of Electricity Demand and Wholesale Prices in Ireland Using Data Mining Techniques

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Colab](https://img.shields.io/badge/Run%20in-Google%20Colab-orange?logo=google-colab)
![License](https://img.shields.io/badge/License-MIT-green)
![DCU](https://img.shields.io/badge/DCU-CA683%20Data%20Mining-red)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

**CA683 Data Mining — MSc Data Analytics, Dublin City University**

**Team:** Durga Prasad Narsing · Khushi Manoj Kadam · Tushar Meena · Shruti Rajesh Tuteja

---

## What This Project Is About

Ireland's electricity market is one of the most weather-sensitive in Europe. Wind generation can swing from near zero to covering over 80% of national demand within a matter of hours. This project asks a straightforward but technically challenging question — how accurately can electricity demand and wholesale prices in the Irish Single Electricity Market (SEM) be predicted using weather and grid conditions?

To answer that, we combined three open-access Irish datasets into one unified hourly time series and applied a full CRISP-DM data mining pipeline — from raw data all the way through to trained predictive models, systematic evaluation, and actionable conclusions about when and why prices change.

---

## Key Results

| Target | Algorithm | MAE | R² | Baseline Improvement |
|---|---|---|---|---|
| All-Island Demand | Random Forest | 89.26 MW | 0.9750 | +88% |
| Wholesale Price | Random Forest | 6.13 EUR/MWhe | 0.9719 | +87% |
| Wholesale Price | XGBoost | 6.01 EUR/MWhe | 0.9731 | +83% |
| Wholesale Price | Linear Regression | 8.22 EUR/MWhe | 0.9424 | +83% |

5-fold cross-validation confirmed the Random Forest results:
- Demand: **90.01 MW** [88.20, 91.81] at 95% confidence
- Price: **6.29 EUR/MWhe** [6.13, 6.46] at 95% confidence

---

## What We Found

1. **Time of day is the strongest structural driver.** Evening peak hours (17:00–19:00 UTC) consistently produce the highest prices across every season and weather condition.

2. **Cold weather amplifies demand and price.** Below 5°C, All-Island demand rises sharply due to heating load. The top 10% of highest-price hours had meaningfully lower average temperatures than the bottom 10%.

3. **Wind suppresses prices through the merit order effect.** When national average wind speed exceeds 15 knots, cheap wind generation displaces expensive gas plant, visibly pushing prices down.

4. **The worst spikes happen when everything aligns badly** — cold weather, low wind, evening peak, and a weekday all at once.

---

## Data Sources

All three datasets are publicly available — nothing is synthetic or generated.

| # | Dataset | Kaggle Source | Coverage | Contents |
|---|---|---|---|---|
| 1 | 24 Met Éireann station CSVs | [Hourly Weather Data in Ireland — 24 Stations](https://www.kaggle.com/datasets/dariasvasileva/hourly-weather-data-in-ireland-from-24-stations) | Oct 2018 – Feb 2022 | Hourly temp, wind speed, rainfall, humidity, pressure, dew point, vapour pressure |
| 2 | EirGrid system data (5 Excel files) + Ireland.csv prices | [Ireland Electricity Data](https://www.kaggle.com/datasets/gamalielkan/ireland-electricity-data) | Jan 2018 – Nov 2025 (EirGrid) · Oct 2018 – Jan 2026 (Prices) | 15-min AI Demand, AI Wind, AI Solar, SNSP · Hourly SEM prices (EUR/MWhe) |

> **Note:** The Kaggle links above are the original data sources. In the notebook, files are uploaded manually — see the step-by-step guide below.

### The 24 Met Éireann Stations Used

| ID | Station | Region |
|---|---|---|
| 175 | Phoenix Park | Dublin |
| 275 | Mace Head | Galway |
| 375 | Oak Park | Carlow |
| 518 | Shannon Airport | Clare |
| 532 | Dublin Airport | Dublin |
| 575 | Moore Park | Cork |
| 675 | Ballyhaise | Cavan |
| 775 | Sherkin Island | Cork |
| 875 | Mullingar | Westmeath |
| 1075 | Roches Point | Cork |
| 1175 | Newport | Mayo |
| 1275 | Markree | Sligo |
| 1375 | Dunsany | Meath |
| 1475 | Gurteen | Tipperary |
| 1575 | Malin Head | Donegal |
| 1775 | Johnstown II | Wexford |
| 1975 | Mt Dillon | Roscommon |
| 2075 | Finner | Donegal |
| 2175 | Claremorris | Mayo |
| 2275 | Valentia Observatory | Kerry |
| 2375 | Belmullet | Mayo |
| 3723 | Casement Aerodrome | Dublin |
| 3904 | Cork Airport | Cork |
| 4935 | Knock Airport | Mayo |

---

## How to Run

### Requirements

- Google account (for Colab) — that is all
- No local Python installation needed

### Step-by-Step

**Step 1 — Download the data files**

**From Kaggle Dataset 1** — [Hourly Weather Data in Ireland (24 Stations)](https://www.kaggle.com/datasets/dariasvasileva/hourly-weather-data-in-ireland-from-24-stations)

Download all 24 station CSV files. You need these exact filenames:

```
175_phoenix_park.csv        275_mace_head.csv           375_oak_park.csv
518_shannon_airport.csv     532_dublin_airport.csv      575_moore_park.csv
675_ballyhaise.csv          775_sherkinisland.csv        875_mullingar.csv
1075_roches_point.csv       1175_newport.csv            1275_markree.csv
1375_dunsany.csv            1475_gurteen.csv            1575_malin_head.csv
1775_johnstownii.csv        1975_mt_dillon.csv          2075_finner.csv
2175_claremorris.csv        2275_valentia_observatory.csv  2375_belmullet.csv
3723_casement.csv           3904_cork_airport.csv       4935_knock_airport.csv
```

**From Kaggle Dataset 2** — [Ireland Electricity Data](https://www.kaggle.com/datasets/gamalielkan/ireland-electricity-data)

Download all 5 EirGrid Excel files and the price CSV:

```
2018_2019_System_Data_Ireland.xlsx
2020_2021_System_Data_Ireland.xlsx
2022_2023_System_Data_Ireland.xlsx
2024_System_Data_Ireland.xlsx
2025_System_Data_Ireland_until_Nov.xlsx
Ireland.csv
```

**Step 2 — Open the notebook in Google Colab**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/D-Durga1728/ireland-electricity-weather/blob/main/Weather_Driven_Ireland.ipynb)

Or manually: go to [colab.research.google.com](https://colab.research.google.com) → File → Upload notebook → select `Weather_Driven_Ireland.ipynb`

**Step 3 — Run Cell 1** — installs all libraries (~30 seconds)

**Step 4 — Run Cell 2** — a file picker opens. Upload all **30 files** at once:
- 24 station weather CSVs (from Dataset 1)
- 5 EirGrid system Excel files (from Dataset 2)
- `Ireland.csv` prices file (from Dataset 2)

**Step 5 — Runtime → Run All** — everything else runs automatically

Total runtime is roughly 5–8 minutes. The final cell downloads all outputs automatically.

### What You Get as Output

```
price_feature_importance.csv     — feature importance rankings
fig_demand_vs_temp.png           — scatter: demand vs temperature
fig_price_vs_wind.png            — scatter: price vs wind speed (merit order)
fig_hourly_patterns.png          — intra-day price and demand bar charts
fig_price_timeseries.png         — monthly price series 2018–2022
fig_model_comparison.png         — 4-algorithm comparison bar chart
fig_demand_eval.png              — actual vs predicted + residuals + CV folds (demand)
fig_price_eval.png               — actual vs predicted + residuals + CV folds (price)
fig_feature_importance.png       — top feature importance chart
fig_weather_ablation.png         — price model with vs without weather features
fig_clustering.png               — K-Means price regime analysis
fig_weather_price_conclusion.png — weather conditions vs price summary (4 panels)
```

---

## Methodology — CRISP-DM

```
Business Understanding  →  Grid operators, energy traders, policymakers need accurate
                           short-term forecasts to balance supply and manage costs.

Data Understanding      →  Three heterogeneous sources at different resolutions and
                           formats. EDA reveals demand-temperature and price-wind
                           relationships. 24-station spatial averaging.

Data Preparation        →  EirGrid 15-min data aggregated to hourly. 2018–2021 AI
                           columns reconstructed from IE + NI components. All three
                           sources merged on UTC datetime. Lag features and time
                           features engineered.

Modelling               →  Four algorithms compared per target: Dummy (baseline),
                           Linear Regression, Random Forest, XGBoost.
                           Hyperparameters: n_estimators=100, random_state=42.

Evaluation              →  MAE, RMSE, R², MAPE. 5-fold cross-validation with 95%
                           confidence intervals. Train vs test error for overfitting
                           diagnosis. Weather ablation study. K-Means clustering.

Deployment              →  Full Colab notebook for reproduction.
                           All charts and CSVs download automatically in the last cell.
```

---

## Features Used

| Short form | Full name | Description |
|---|---|---|
| `df_f` | dataframe features | Final merged dataset after feature engineering |
| `wx_nat` | weather national | Hourly average across all 24 stations |
| `rf_d` | random forest demand | Demand prediction model |
| `rf_p` | random forest price | Price prediction model |
| `bl_d` / `bl_p` | baseline demand/price | DummyRegressor (mean prediction) |
| `hr` | hour | Hour of day (0–23) |
| `dow` | day of week | Monday=0, Sunday=6 |
| `mon` | month | Month number (1–12) |
| `wknd` | weekend flag | 1 if Saturday or Sunday, else 0 |
| `p_lag1` | price lag 1 hour | SEM price from one hour ago |
| `p_lag24` | price lag 24 hours | SEM price from same hour yesterday |
| `d_lag24` | demand lag 24 hours | AI Demand from same hour yesterday |
| `SNSP` | System Non-Synchronous Penetration | % of generation from non-synchronous sources |

---

## Repository Structure

```
ireland-electricity-weather/
│
├── Weather_Driven_Ireland.ipynb     ← Main Colab notebook (run this)
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
│
├── data/
│   └── README.md                    ← Where to download each dataset (Kaggle links)
│
└── docs/
    └── project_structure.md         ← Full pipeline documentation
```

---

## Dependencies

```
pandas>=2.0.0
numpy>=1.24.0
scikit-learn>=1.3.0
xgboost>=1.7.0
matplotlib>=3.7.0
seaborn>=0.12.0
scipy>=1.10.0
openpyxl>=3.1.0
joblib>=1.3.0
```

All install automatically in Cell 1 of the notebook.

---

## References

1. Government of Ireland, "Climate Action Plan 2024," Department of the Environment, Climate and Communications, Dublin, 2024.
2. EirGrid, "EirGrid Annual Renewable Report 2023," EirGrid Group, Dublin, 2023.
3. Commission for Regulation of Utilities (CRU), "Integrated Single Electricity Market (I-SEM): Final Decisions," Dublin, 2018.
4. R. Weron, "Electricity price forecasting: A review of the state-of-the-art," *International Journal of Forecasting*, vol. 30, no. 4, pp. 1030–1081, 2014.
5. C. Lynch et al., "Forecasting Day-Ahead Electricity Prices in Irish Markets," *Energies*, vol. 14, no. 22, p. 7587, 2021.
6. F. Arci et al., "Forecasting Short-term Wholesale Prices on the Irish SEM," *IJECE*, vol. 8, no. 6, pp. 4060–4078, 2018.
7. C. Okonji, "Electricity Price Forecasting in the Ireland Day Ahead Market," MSc Thesis, National College of Ireland, 2023/24.
8. Met Éireann, "Provisional State of the Irish Climate Report 2023," Dublin, 2023.
9. S. Lyons and D. Morales-Acevedo, "What is the Effect of Weather on Household Electricity Consumption? Empirical Evidence from Ireland," *Energy Research & Social Science*, 2022.
10. F. Sensfuss et al., "The merit-order effect," *Energy Policy*, vol. 36, no. 8, pp. 3086–3094, 2008.
11. J. Lago et al., "Forecasting spot electricity prices," *Applied Energy*, vol. 221, pp. 386–405, 2018.
12. F. Ziel and R. Weron, "Day-ahead electricity price forecasting with high-dimensional structures," *Energy Economics*, vol. 70, pp. 396–420, 2018.
13. L. Breiman, "Random Forests," *Machine Learning*, vol. 45, no. 1, pp. 5–32, 2001.
14. P. Chapman et al., "CRISP-DM 1.0: Step-by-step data mining guide," SPSS Inc., 2000.
15. T. G. Dietterich, "Approximate statistical tests for comparing supervised classification learning algorithms," *Neural Computation*, vol. 10, no. 7, pp. 1895–1923, 1998.

---

## About

This project was completed as the continuous assessment for **CA683 Data Mining** in the **MSc Data Analytics** programme at **Dublin City University (DCU)**, School of Computing, 2025–2026.

| Name | GitHub |
|---|---|
| Durga Prasad Narsing | [@D-Durga1728](https://github.com/D-Durga1728) |
| Khushi Manoj Kadam | — |
| Tushar Meena | — |
| Shruti Rajesh Tuteja | — |
