# Probabilistic forecasting of daily PM2.5 in Jakarta using meteorological normalisation and adaptive conformal inference

Code and data for the article:

> Faidah, D. Y., Pontoh, R. S., Winarni, S., Mohamed, N. & Syahputra, Y. F. Probabilistic forecasting of daily PM2.5 in Jakarta using meteorological normalisation and adaptive conformal inference. *Scientific Reports* (submitted).

## Contents

| Folder | File | Description |
|---|---|---|
| `notebooks/` | `PM25_Jakarta_forecasting.ipynb` | Complete analysis: data, meteorological normalisation, component forecasts, conformal intervals, evaluation, TreeSHAP and scenarios |
| `results/` | `PM25_Jakarta_results.xlsx` | All result tables and the forecasts for 2024–2025 |

## Data

The input data are daily PM2.5 and meteorological data from the Environmental Agency of DKI Jakarta Province (Dinas Lingkungan Hidup Provinsi DKI Jakarta) for the monitoring stations DKI1 (Bundaran HI), DKI2 (Kelapa Gading) and DKI3 (Jagakarsa). The data were used under permission and are not included in this repository. They are available from the corresponding author (defi.yusti@unpad.ac.id) on reasonable request, with the permission of the agency.

The notebook expects two files with the sheet `Daily_data`:

- `PM25_Jakarta_DKI1-DKI3_2020-2025_raw.xlsx`: columns `Date`, `Station`, `Station name`, `PM2.5 (µg/m³)`, `Solar radiation (W/m²)`, `Air temperature (°C)`, `Relative humidity (%)`, `Wind speed (m/s)`, `Wind direction (°)`, `Wind direction sin`, `Wind direction cos`, `Rainfall (mm)`. Missing values are empty cells.
- `PM25_Jakarta_DKI1-DKI3_2020-2025_imputed.xlsx`: the same columns with no missing values, plus flag columns `Flag PM2.5`, `Flag solar radiation`, `Flag air temperature`, `Flag relative humidity`, `Flag wind speed`, `Flag wind direction`, `Flag rainfall` (0 = measured, 1 = MissForest, 2 = Kalman smoothing).

## How to run

1. Open `notebooks/PM25_Jakarta_forecasting.ipynb` in Google Colab or Jupyter.
2. Put the two data files in the folder set by `DATA_DIR` (default `/content`).
3. Run all cells. The first run takes about 30–45 min on a CPU. Intermediate results are cached in `results/cache`.

Python 3.10 or later. Package versions used in the article are in `requirements.txt`. All random processes use the seed 42.

## Licence

Code: MIT licence (`LICENSE`). The data are not covered by this licence.

## Citation

See `CITATION.cff`.
