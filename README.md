# EM Policy Rate Monitor

**Where are 14 emerging-market central banks relative to the policy rate their fundamentals imply, and which receive/pay pairs does that suggest?**

The notebook builds an out-of-sample fair value for each policy rate from free BIS data. It flags the central banks that look too tight or too loose and turns those gaps into cross-country relative-value pairs. It backtests whether past gaps actually closed and shows how each fair value moves under Fed, dollar and inflation shocks. Everything ends in a one-file interactive dashboard and a morning note.

![Dashboard overview](docs/dashboard_overview.png)

---

## Current read (BIS data to November 2026)

| | Country | Policy rate | Fair value | Gap | z | Read |
|---|---|---|---|---|---|---|
| Most over-tight | Colombia | 12.25% | 8.39% | **+386bp** | +1.5 | Receive |
| | Indonesia | 6.00% | 5.05% | +95bp | +1.2 | Receive |
| Most over-loose | China | 3.00% | 4.32% | **−132bp** | −1.1 | Pay |
| | Thailand | 1.00% | 3.55% | −255bp | −1.0 | Pay |

**Top relative-value pairs** (kept only where Ridge and the random forest agree on the sign of both legs):

| Trade | z spread | Gap spread |
|---|---|---|
| Receive Colombia / pay China | 2.6 | 519bp |
| Receive Colombia / pay Thailand | 2.6 | 641bp |
| Receive Indonesia / pay China | 2.3 | 227bp |

- Colombia's case is backed by a real exchange rate 34% above its 5-year average, a rich currency that leaves room to cut.
- No gap is past |z| 2, so there are no high-conviction alerts this month. Four warnings are live: the two models disagree on Chile (new) and Czechia, and Colombia (rich) and India (cheap) have extreme real exchange rates.

![Fair-value gaps today](outputs/figures/08_gaps_today.png)

## Does the signal work?

Every fair value in the backtest is **out of sample**. From 2012 the models are refit every quarter on only the data that was published at that date (CPI and FX lagged 1 month, quarterly credit data 6 months).

- **Alert hit rate.** When a gap crossed |z| 2, the policy rate moved 25bp+ toward fair value within 6 months **40%** of the time. The base rate in any month is **26%**. That's 42 episodes: a useful screen, but a small sample.
- **Across all months**, the gap's correlation with the next 6 months' move toward fair value is **0.26**, and it's positive in all 14 countries. Gaps close, but slowly and noisily.
- **Accuracy.** The out-of-sample fair value misses by **123bp** on average (mean absolute error over 2,422 country-months). The best fit is Indonesia (60bp), the worst Poland (215bp).

![Alert track record](outputs/figures/11_track_record.png)

## Method

1. **Data.** Seven BIS tables (policy rates, CPI, real and nominal effective exchange rates, FX, credit-to-GDP gap, debt service ratio, USD credit) for 17 EM countries plus the US. They come from the BIS SDMX API, which is free and needs no key, and are built into a point-in-time monthly panel from 2000.
2. **Fair value.** An EM-adapted Taylor rule. Policy rate is modelled on inflation (level, 6-month momentum, 12-month change), the Fed rate and its change, FX and broad-dollar moves, REER valuation, the credit gap and debt service, with country fixed effects. It's fitted two ways, a **Ridge regression** (interpretable) and a **random forest** (non-linear), and averaged.
3. **Gap and z-score.** `gap = policy rate − fair value`. `z = gap / RMS of that country's past out-of-sample misses`, so each gap is judged against how wrong the model usually is for that country.
4. **Explainability.** A Ridge waterfall breaks each fair value into the bp contribution from every input.
5. **Relative value.** Pairs rank a too-tight country against a too-loose one by z-spread, which also nets out part of the shared Fed exposure.
6. **Scenarios.** Fed ±100bp, USD +10%, global inflation +1pp and a combined risk-off shock are run through both models. The Fed beta comes from history.
7. **Alerts and note.** A rules engine (critical / serious / warning / info) tracks new, ongoing and resolved alerts month to month. It feeds a morning note in which every number is checked against a facts file.

![Why Colombia's fair value is 8.4%](outputs/figures/10_explainability.png)

## The dashboard

`dashboard/index.html` is one self-contained file, so you can download it and open it in any browser with no install or server. It has seven tabs: Overview, Country, Cross-country, Scenarios (build any Fed / USD / inflation shock), Models, Data health and Settings (change thresholds live).

| Country view | Cross-country view |
|---|---|
| ![Country](docs/dashboard_country.png) | ![Cross-country](docs/dashboard_cross_country.png) |

## Limitations and what I'd add next

- **No market pricing.** The model compares policy to fundamentals, not to what the curve already discounts. A gap only matters if OIS/swaps haven't priced the move. Netting out OIS-implied moves is the first thing to add.
- Monthly frequency, with no meeting calendar or forward guidance.
- Short EM histories with regime changes. The pooled panel helps but doesn't fully solve it, which is why Turkey is chart-only.
- Credit-gap data gets revised.

## Run it yourself

**With Anaconda (no terminal):**
1. Download this repo (green **Code** button → **Download ZIP**) and unzip it.
2. Open **Anaconda Navigator → Environments → Import**, choose `environment.yml`, and click **Import**.
3. Launch **JupyterLab** in the new `em-rates` environment, open `notebooks/em_rates_monitor.ipynb` and choose **Run → Run All Cells**.

**With a terminal:**
```bash
conda env create -f environment.yml && conda activate em-rates
jupyter lab notebooks/em_rates_monitor.ipynb
```
or `pip install -r requirements.txt`.

A full run takes about a minute. It pulls the latest BIS data, refits everything and rewrites `data/`, `outputs/` and `dashboard/`. The config cell at the top sets countries, thresholds and scenarios. Set `REFRESH_DATA = False` to run offline from the cached data in `data/raw/`.

## Repository layout

```
notebooks/em_rates_monitor.ipynb   the full analysis, top to bottom
dashboard/index.html               interactive dashboard (open in a browser)
outputs/
  morning_note.md                  this month's note
  fair_value.csv                   walk-forward fair values, gaps, z-scores
  rv_pairs.csv, alerts.csv         trade ideas and live alerts
  scenarios.csv, fed_beta.csv      shock sensitivities
  track_record.csv, model_metrics.csv
  figures/                         every chart as PNG
data/
  raw/                             BIS tables exactly as downloaded
  processed/                       clean monthly panel + data dictionary
docs/                              dashboard screenshots for this README
```

**Data source:** Bank for International Settlements, [statistics API](https://stats.bis.org/api-doc/v1/) (WS_CBPOL, WS_LONG_CPI, WS_EER, WS_XRU, WS_CREDIT_GAP, WS_DSR, WS_GLI).

---

*Parthiv Konakanchi.* Built in Python (pandas, scikit-learn, matplotlib, ECharts).
