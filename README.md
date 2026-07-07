# Stock–Bond Diversification Under VaR and ES

Has the stock–bond diversification benefit eroded since 2022 — and does that
erosion look different under Value-at-Risk (VaR) than under Expected Shortfall
(ES)?

The analysis is motivated by *"Soaring borrowing costs could trigger
correction, big investors warn"* (Financial Times, 19 May 2026) and works with
daily data from 2007 to May 2026 on three ETFs — SPY (US equities), AGG (broad
US bonds) and TLT (long-duration Treasuries) — plus Treasury yields and T-bill
rates from FRED.

## What's inside

Everything lives in a single notebook,
[`stock_bond_diversification.ipynb`](stock_bond_diversification.ipynb),
organised as nine sequential phases:

| Phase | Contents |
|-------|----------|
| 0 | Data pipeline: Yahoo Finance / FRED downloads, log returns, monthly-rebalanced 60/40 portfolio, data-quality checks |
| 1, 1b | EDA by regime; Sharpe glide path and diversification-ratio decomposition of the post-2022 recovery |
| 2 | Rolling stock–bond correlation (60/90/252-day windows) |
| 3 | DCC-GARCH conditional correlation (Engle 2002 two-step, DCC layer implemented from scratch) |
| 4 | GJR-GARCH leverage-effect test on SPY, with a zoom on the 2026 Iran-strike/ceasefire episode |
| 5, 5b | Mean-variance efficient frontiers by regime; long-only vs shorts-allowed tangency portfolios |
| 6 | Rolling 95% historical VaR and ES, ES/VaR tail-fatness ratio, bootstrap confidence intervals |
| 7, 7b | Subadditivity gap test (VaR vs ES), absolute and normalised by the weighted-sum benchmark |
| 8 | Mean-ES (Rockafellar–Uryasev LP) vs Mean-VaR (grid search) portfolio selection at three regime endpoints |
| 9 | Robustness: repeat the key results with TLT in place of AGG |

The sample is split into three regimes for grouping and visualisation:
pre-2022, the 2022 rate-shock year, and post-2022 (2023 to May 2026).

## Running it

```bash
pip install -r requirements.txt
jupyter notebook stock_bond_diversification.ipynb
```

Run the cells top to bottom — later phases reuse functions and intermediate
CSVs produced by earlier ones. All data is downloaded at runtime (no data
files ship with the repo); intermediate CSVs are written to `data/` and
charts to `figures/`, both created automatically by the setup cell.

The notebook also runs on Google Colab: uncomment the `pip install` line in
the first code cell.

### Data sources

- **Yahoo Finance** (via `yfinance`): SPY, AGG, TLT adjusted closes; `^TNX`,
  `^TYX`, `^IRX` as fallback yield proxies
- **FRED** (via `pandas-datareader`, with a direct-CSV fallback): DGS10,
  DGS30, DGS3MO

## Context

Individual coursework project for a Financial Analytics module (MSc, 2026).
