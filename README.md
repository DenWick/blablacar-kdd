# BlaBlaCar demand forecasting — Data Mining project

Forecasting route-level carpooling demand in Spain (Nov 2017 – Oct 2019) and recommending where drivers are needed, following the KDD process.

**Authors:** Andrea Cocurullo, Leonardo Dalla Mura, George Hulubina, Ionescu-Telibasa Denis-Alexandru, Orhan Kaya

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DenWick/blablacar-kdd/blob/main/notebooks/BlaBlaCar_final.ipynb)

Repository: https://github.com/DenWick/blablacar-kdd

## Contents
| File | What it is |
|---|---|
| `notebooks/BlaBlaCar_final.ipynb` | Final notebook: the whole KDD process, from the raw file to models, evaluation and conclusions |
| `notebooks/BlaBlaCar_deliverable2.ipynb` | Deliverable 2 notebook (data preparation and exploratory analysis) |
| `figures/` | Figures produced by the final notebook (used in the presentation) |
| `docs/` | Initial report (deliverable 1), progress report (deliverable 2), final presentation (`BlaBlaCar_presentation.pptx`) |

## How to run
1. Open the notebook in Google Colab (badge above).
2. Provide the raw file `DATOS_BLABLACAR.7z` (75 MB): upload it when the notebook asks, put it in `MyDrive/`, or set `RAW_7Z_URL` in the setup cell. The data is course material and is not published in this repository.
3. *Runtime → Run all* (standard CPU runtime; about 15–25 minutes — a full local run takes about 11).

## Data mining methods (course algorithms)
- **Unsupervised:** PCA, K-means (checked with K-medoids), hierarchical clustering (Ward link, plus single link to show chaining), DBSCAN, association rules (Apriori).
- **Supervised:** decision trees and tree ensembles — Random Forest (bagging) and Gradient Boosting (boosting, LightGBM implementation).

## Main results
The data is split in time: **train** Nov 2017 – Apr 2019 (models learn), **validation** May – Jul 2019 (settings and model choice), **test** Aug – Oct 2019 (untouched, used once for the final scores). Each result below says which data it is measured on.

- **Route segments** (training period only, so they can be used as a feature without seeing the test): routes form a continuum between *Friday outbound* and *Sunday return* weekly profiles; K-means (k = 4, confirmed by K-medoids) gives the segments.
- **Forecast 14 days ahead** for 5,365 core routes (test period Aug – Oct 2019), WAPE: naive **0.56**, decision tree **0.54**, Random Forest **0.51**, Gradient Boosting **0.46**.
- **Probability of at least one booking** (test period Aug – Oct 2019): AUC **0.93** (Gradient Boosting).
- **Routes without history** (20% of routes chosen at random and never seen in training): R² of log two-year demand from **0.14** (classic gravity model) to **≈0.79** (Gradient Boosting with network features).

## Data
The BlaBlaCar data was provided for the course and contains only aggregated counts per route and day (no personal data). Enrichment: SoftLine GeoDB (INE / CNIG municipalities) and `python-holidays` (national and regional calendars).
