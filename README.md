# Forecasting BlaBlaCar demand and recommending where drivers should publish

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DenWick/blablacar-kdd/blob/main/notebooks/BlaBlaCar_KDD_final.ipynb)

Data mining course project (ESI UCLM). Full KDD process on two years of BlaBlaCar activity in Spain
(11.3 million daily origin–destination records, Nov 2017 – Oct 2019).

**Authors:** Andrea Cocurullo, Leonardo Dalla Mura, George Hulubina, Ionescu-Telibasa Denis-Alexandru, Orhan Kaya

## What the project does

| Objective | Method |
| --- | --- |
| O1 · Forecast confirmed seats per route and day, 14 days ahead | LightGBM (Tweedie) vs naive baselines |
| O2 · Probability that a route-day gets at least one passenger | LightGBM classifier |
| O3 · Recommend where and when drivers should publish | Expected-occupancy ranking, backtested |
| O4 · Estimate demand on routes with little or no history | Gravity model vs LightGBM on route attributes |
| O5 · Detect days of abnormal demand | Robust residual analysis |

## Repository layout

```
notebooks/BlaBlaCar_KDD_final.ipynb   final notebook: selection → preprocessing → transformation → EDA → models → evaluation
notebooks/BlaBlaCar_deliverable2.ipynb   deliverable 2 (data preparation and EDA only)
figures/                              charts exported by the notebook (used in the report and slides)
requirements.txt                      Python packages (Colab already has most of them)
```

## How to run

1. Open the notebook in Colab with the badge above.
2. Make the raw file available, in one of three ways:
   - the notebook downloads it from this repository's release `v1.0` (`RAW_URL` in section 0.1), or
   - put `DATOS_BLABLACAR.7z` in Google Drive at `MyDrive/BlaBlaCar/`, or
   - upload it when the notebook asks.
3. *Runtime → Run all* (about 10–20 minutes, ~8 GB of RAM).

The raw data is course material and is not committed to the repository (see `.gitignore`).

## External data

- [SoftLine GeoDB](https://github.com/softline-informatica/softlinegeodb): INE municipality codes, provinces, regions,
  population and CNIG coordinates (downloaded by the notebook).
- [holidays](https://pypi.org/project/holidays/): national and regional public holidays of Spain.
