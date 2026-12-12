# Chronos-Bolt vs. HAR for Realized Volatility Forecasting

Carol Yeung

## Overview

This project aims to test whether Amazon's Chronos-Bolt, a pretrained time series foundation model, forecasts stock index volatility better than the heterogeneous autoregressive (HAR) model, a simple regression that is a standard benchmark. I forecast log realized volatility of the S&P 500, FTSE 100, and Nikkei 225 one and five days ahead, over a test period from February 2010 to January 2020.

Models compared:
- Random walk (today's value as the forecast)
- HAR re-estimated 3 times on an expanding window
- HAR re-estimated daily on a rolling 630-day window
- Chronos-Bolt Small, zero-shot
- Chronos-Bolt Small, fine-tuned on each index's own history

The forecasts are evaluated with MSE and QLIKE, Diebold-Mariano tests against daily HAR, and separately on spike days and calm days.

## Data

The project uses Oxford-Man Institute's Realized Library (daily 5-minute realized variance, `rv5`). The original library is no longer available, so I used an archived copy on the ZBW Journal Data Archive:

https://journaldata.zbw.eu/dataset/recurrent-conditional-heteroskedasticity/resource/84dd781f-2d97-4f96-8ede-84e7b4b0eda8

Download `oxfordmanrealizedvolatilityindices.xlsx` and put it in the top folder of this repo. The data file is not included here.

## Repository structure

```
DS507_Final_Project_Report.pdf             project report
requirements.txt                           Python packages
notebooks/har_random_walk_forecasts.ipynb  random walk and HAR forecasts; makes Fig. 1
notebooks/chronos_forecasts.ipynb          Chronos-Bolt zero-shot and fine-tuned forecasts (Google Colab)
notebooks/forecast_evaluation.ipynb        MSE, QLIKE, DM tests, spike/calm split; makes Fig. 2
results/                                   forecast CSVs and evaluation tables
figs/                                      figures used in the report
```

## How to run

The notebooks are Jupyter notebooks (`.ipynb`), so open them in Jupyter Notebook, JupyterLab, or VS Code. Install the packages with `pip install -r requirements.txt`, then run the three notebooks in this order:

1. `har_random_walk_forecasts.ipynb` (any computer, no GPU needed): writes the 6 forecast CSVs (`results/forecasts_<index>_h<1 or 5>.csv`) with the random walk and HAR columns.
2. `chronos_forecasts.ipynb` (Google Colab with a T4 GPU): upload the data file and the 6 CSVs to the Colab session. The notebook adds a `chronos_zs` column and then a `chronos_ft` column, and downloads the updated CSVs, which replace the ones in `results/`. Zero-shot forecasting takes under 10 seconds per index; the 9 fine-tuning fits take about 14 minutes in total.
3. `forecast_evaluation.ipynb` (any computer, no GPU needed): reads the 6 CSVs and writes `table3_metrics.csv`, `dm_tests.csv`, `spike_calm.csv`, and Fig. 2.

`chronos_forecasts.ipynb` was run once, in order, and the CSVs in `results/` are its outputs, so `forecast_evaluation.ipynb` can be run without rerunning Chronos.

Note: rerunning `har_random_walk_forecasts.ipynb` overwrites the 6 CSVs without the Chronos columns.
