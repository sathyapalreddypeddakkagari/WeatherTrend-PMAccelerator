# Weather Trend Forecasting — PM Accelerator Tech Assessment

> **PM Accelerator Mission:** *"By making industry-leading tools and education available to individuals from all backgrounds, we level the playing field for future PM leaders. This is the PM Accelerator motto, as we grant aspiring and experienced PMs what they need most – Access."* — [pmaccelerator.io](https://www.pmaccelerator.io/)

End-to-end analysis and forecasting of the [Global Weather Repository](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository) — 152,022 daily readings for 268 cities in 211 countries (May 2024 → July 2026, 41 features).

## Results at a glance

45-day-ahead forecast of the global daily mean temperature, evaluated on a strict time-based holdout:

| Model | MAE (°C) | RMSE (°C) | MAPE |
|---|---|---|---|
| **Ensemble (avg of 4 models)** | **0.340** | **0.389** | **1.48%** |
| SARIMAX + Fourier seasonality | 0.382 | 0.447 | 1.66% |
| Holt-Winters | 0.415 | 0.509 | 1.83% |
| Random Forest (calendar features) | 0.441 | 0.604 | 1.89% |
| XGBoost (calendar features) | 0.524 | 0.608 | 2.31% |
| Seasonal naive baseline | 1.926 | 1.998 | 8.42% |

Every model beats the baseline 4–6×; the ensemble beats the best single model by a further ~11%.

![Forecast comparison](reports/output.png)

## How to run

```bash
git clone <this-repo>
cd Weather_Trend_Forecasting

python -m venv venv
venv\Scripts\activate          # Windows  (Linux/Mac: source venv/bin/activate)
pip install -r requirements.txt

jupyter notebook               # open either notebook and Run All
```

Everything lives in two fully-executed, heavily-commented notebooks (all outputs included, so they are readable on GitHub without running anything). The **first cell in both notebooks will downloads the dataset from Kaggle automatically** on a fresh clone — the dataset is public, no account or API key needed.

- [`src/Basic_Analysis.ipynb`](src/Basic_Analysis.ipynb) — profiling, cleaning & preprocessing, EDA, and a Holt-Winters forecast vs a seasonal-naive baseline
- [`src/Advanced_Analysis.ipynb`](src/Advanced_Analysis.ipynb) — anomaly detection, 5-model comparison + ensemble, climate / air-quality / feature-importance / spatial / geographical analyses

Both notebooks use relative paths and are verified to execute top-to-bottom on a fresh kernel (`jupyter nbconvert --execute`).
The full written analysis is in [`reports/REPORT.md`](reports/REPORT.md).

## Project structure

```
├── data/                  # dataset (git-ignored; auto-downloaded by the notebooks' first cell)
├── src/
│   ├── Basic_Analysis.ipynb       # executed notebook: cleaning, EDA, basic model
│   └── Advanced_Analysis.ipynb    # executed notebook: anomalies, ensemble, advanced analyses
├── reports/
│   ├── Final Report          # full write-up with all findings
│   ├── model_results.csv  # forecast metrics table
│   └── figures/           # all 12 generated figures
├── requirements.txt
└── README.md
```

## Methodology summary

**Data cleaning.** The raw file has *no* NaNs — but validation exposed missing data disguised as sentinel values (−9999 in CO/SO₂ columns) and physically impossible readings (79.3 °C temperature, 2,963 kph wind, 3,006 mb pressure). These 91 values were nullified and re-imputed by per-city time interpolation. One duplicate (location, timestamp) row dropped; 8 redundant imperial-unit columns removed after validating they are exact conversions; statistical outliers (real heatwaves/storms) deliberately **kept** and flagged, since they are signal, not error. A min-max normalized copy is prepared separately for scale-sensitive models.

**EDA.** Global temperature shows a clean annual cycle; hemispheres are perfectly anti-phased (textbook sanity check). Strongest relationships: temperature and  feels-like (r = +0.98), PM2.5 and  PM10 (+0.69), humidity  UV (−0.55), temperature and  pressure (−0.42).

**Anomaly detection.** Two complementary detectors: per-city z-scores (catches "extreme *for that city*" readings — tropical cities top the list because their variance is tiny) and Isolation Forest (catches unusual *combinations*). Only 8 of ~1,900 flags overlap, confirming the methods are complementary.

**Forecasting.** Time-ordered split (last 45 days held out, never shuffled), all models produce true multi-step forecasts with no access to test-period lags. The ensemble averages Holt-Winters, SARIMAX+Fourier, Random Forest and XGBoost.

**Advanced analyses.** Climate patterns by world region; air-quality vs weather correlations (wind disperses PM2.5; the most polluted cities cluster in South/Central Asia, far above the WHO guideline); feature importance via two independent techniques (impurity & permutation - both rank latitude -> UV -> pressure; model R² = 0.886); spatial temperature gradient by latitude band (26.5 °C equatorial -> 10.9 °C at 45–60°N).

**Limitations.** 26 months of data cannot support genuine *climate* (30-year) conclusions; region-level year-over-year differences partly reflect changing city coverage; two days have sparse coverage (visible as dips in figure 01); air-quality correlations are associations, not causal claims.



## Author

SathyapalReddy Peddakkagari
