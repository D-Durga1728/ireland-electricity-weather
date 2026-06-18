# Data Download Guide

This folder does not contain the raw data files — they are too large for GitHub.
Follow the steps below to download everything you need before running the notebook.

You need **30 files total**: 24 weather CSVs + 5 EirGrid Excels + 1 price CSV.

---

## Dataset 1 — Met Éireann Hourly Weather (24 Stations)

**Kaggle:** https://www.kaggle.com/datasets/dariasvasileva/hourly-weather-data-in-ireland-from-24-stations

**What it contains:** Hourly meteorological observations (temperature, wind speed, rainfall, humidity, pressure) from 24 synoptic stations across all four provinces of Ireland. Coverage: Oct 2018 – Feb 2022.

**How to download:**
1. Go to the Kaggle link above
2. Click **Download** (top right of the dataset page)
3. Extract the ZIP — you will get 24 CSV files

**Files you need (exact filenames — do not rename):**

```
175_phoenix_park.csv
275_mace_head.csv
375_oak_park.csv
518_shannon_airport.csv
532_dublin_airport.csv
575_moore_park.csv
675_ballyhaise.csv
775_sherkinisland.csv
875_mullingar.csv
1075_roches_point.csv
1175_newport.csv
1275_markree.csv
1375_dunsany.csv
1475_gurteen.csv
1575_malin_head.csv
1775_johnstownii.csv
1975_mt_dillon.csv
2075_finner.csv
2175_claremorris.csv
2275_valentia_observatory.csv
2375_belmullet.csv
3723_casement.csv
3904_cork_airport.csv
4935_knock_airport.csv
```

**Station coverage map:**

| Province | Stations |
|---|---|
| Leinster | Phoenix Park, Dublin Airport, Oak Park, Dunsany, Casement Aerodrome |
| Munster | Moore Park, Sherkin Island, Roches Point, Valentia Observatory, Cork Airport, Shannon Airport |
| Connacht | Mace Head, Newport, Markree, Gurteen, Claremorris, Belmullet, Knock Airport, Mt Dillon |
| Ulster | Ballyhaise, Malin Head, Finner, Mullingar |

---

## Dataset 2 — Ireland Electricity Data (EirGrid System + SEM Prices)

**Kaggle:** https://www.kaggle.com/datasets/gamalielkan/ireland-electricity-data

**What it contains:**
- **5 EirGrid Excel files** — All-Island electricity demand (MW), wind generation (MW), solar generation (MW), and SNSP at 15-minute intervals. Jan 2018 – Nov 2025.
- **Ireland.csv** — Hourly day-ahead wholesale SEM prices (EUR/MWhe) from ENTSO-E Transparency Platform. Oct 2018 – Jan 2026.

**How to download:**
1. Go to the Kaggle link above
2. Click **Download** (top right of the dataset page)
3. Extract the ZIP

**Files you need (exact filenames — do not rename):**

```
2018_2019_System_Data_Ireland.xlsx
2020_2021_System_Data_Ireland.xlsx
2022_2023_System_Data_Ireland.xlsx
2024_System_Data_Ireland.xlsx
2025_System_Data_Ireland_until_Nov.xlsx
Ireland.csv
```

**Note on EirGrid file structure:**
The 2018–2021 files store Ireland (IE) and Northern Ireland (NI) as separate columns. The notebook automatically reconstructs All-Island totals by summing the IE and NI components. The 2022–2025 files contain native All-Island columns and are loaded directly.

---

## Summary Checklist

Before running the notebook, confirm you have all 30 files:

```
Dataset 1 — Weather CSVs (24 files)
☐ 175_phoenix_park.csv
☐ 275_mace_head.csv
☐ 375_oak_park.csv
☐ 518_shannon_airport.csv
☐ 532_dublin_airport.csv
☐ 575_moore_park.csv
☐ 675_ballyhaise.csv
☐ 775_sherkinisland.csv
☐ 875_mullingar.csv
☐ 1075_roches_point.csv
☐ 1175_newport.csv
☐ 1275_markree.csv
☐ 1375_dunsany.csv
☐ 1475_gurteen.csv
☐ 1575_malin_head.csv
☐ 1775_johnstownii.csv
☐ 1975_mt_dillon.csv
☐ 2075_finner.csv
☐ 2175_claremorris.csv
☐ 2275_valentia_observatory.csv
☐ 2375_belmullet.csv
☐ 3723_casement.csv
☐ 3904_cork_airport.csv
☐ 4935_knock_airport.csv

Dataset 2 — EirGrid Excels + Price CSV (6 files)
☐ 2018_2019_System_Data_Ireland.xlsx
☐ 2020_2021_System_Data_Ireland.xlsx
☐ 2022_2023_System_Data_Ireland.xlsx
☐ 2024_System_Data_Ireland.xlsx
☐ 2025_System_Data_Ireland_until_Nov.xlsx
☐ Ireland.csv
```

Once you have all 30 files, open `Weather_Driven_Ireland.ipynb` in Google Colab and upload them all at once when Cell 2 prompts you.
