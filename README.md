# Forecasting the German Base Load — Weekly Floor & Hourly LSTM

A single runnable notebook (`Vishnu_Nallamaru.ipynb`) that models and forecasts
German electricity demand (Open Power System Data, `DE`, 2015 to October 2020)
through a base-load lens: the target is the **weekly minimum** of the hourly
load in GW on Tuesday-anchored weeks — the floor the system never drops below
inside a week, the quantity base-load generation is planned against.

## Aim

Compare four benchmark forecasts, a SARIMA model, a SARIMAX model conditioned
on Berlin temperature, two feature-based tree ensembles and an hourly LSTM on
the same final 104-week (two-year) test window, and judge every model against
the seasonal naive benchmark.

## Data

- Load: OPSD 60-minute file (`time_series_60min_singleindex.csv`), column
  `DE_load_actual_entsoe_transparency`. Downloaded automatically by the
  notebook if not present next to it.
- Temperature: daily Berlin means from the Open-Meteo archive API, cached to
  `berlin_daily_temperature.csv`, with a clearly labelled deterministic
  fallback if both the API and the cache are unavailable.

## Pipeline

1. Slice from 2015-01-01 on the UTC index first, then convert to
   Europe/Berlin, interpolate short gaps, convert MW to GW.
2. Weekly base load `floor_w` = minimum of hourly GW per `W-TUE` week
   (weeks with fewer than 160 of ~168 hours dropped); daily minima `floor_d`;
   the hourly series is kept for the LSTM.
3. Time-ordered split: the final 104 weeks are the test window; everything
   before is training.

## How to run

Open the notebook in Google Colab (or any Jupyter with the packages in
`requirements.txt`) and use *Runtime → Run all*. All paths are relative, all
seeds fixed. `FAST = False` is the submission setting and runs the full
SARIMA grid (p ∈ [0,6], d ∈ [0,2], q ∈ [0,6] × (1,1,1,52), selected by AIC);
the 147 candidate fits are screened in parallel with live progress and the
winner is refit with full default settings before forecasting.

## Models

| Unit | Model |
|---|---|
| 2 | Mean, naive, seasonal naive, drift |
| 3 | SARIMA, full AIC grid, residual diagnostics, 95% intervals |
| 4 | SARIMAX + Berlin temperature (mean, HDD base 18.0, CDD base 21.0) — conditional forecast |
| 5 | ExtraTrees (primary) and Bagging(DecisionTree) (secondary), recursive 104-week rollout |
| 6 | Hourly LSTM (168-hour look-back), hyperparameter sweep, free-run rollout aggregated to weekly minima |

## Evaluation

MAE, RMSE, MASE and Bias on the shared test window; MASE ratio against
seasonal naive; regime diagnostics (festive ISO weeks 52/1/2, five hottest and
five coldest weeks); summer/winter error asymmetry; pre-2020 vs 2020 split.

## Leakage policy

Lag and rolling features are built from shifted series only; the recursive
rollouts feed predictions, never test actuals, back into the lags; the LSTM
scaler is fit on training hours only; realised test-window temperature makes
the SARIMAX a conditional (not operational) forecast and is labelled as such.

## Outputs

Written at run time under `outputs/`: `figures/master_forecast_comparison.png`,
`forecasts/all_forecasts.csv`, `metrics/model_comparison.csv`.

## Files

- `Vishnu_Nallamaru.ipynb` — the analysis notebook (run top-to-bottom)
- `requirements.txt` — package list
- `berlin_daily_temperature.csv` — temperature cache (recreated on demand)
- `time_series_60min_singleindex.csv` — raw data (optional local copy)
