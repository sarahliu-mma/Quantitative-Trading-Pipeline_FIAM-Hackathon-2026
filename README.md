# Quantitative Trading Pipeline – FIAM Hackathon 2026

An end-to-end, monthly cross-sectional equity pipeline built for the FIAM–McGill Asset Management Hackathon 2026. It builds an investable U.S. stock universe from firm characteristics, predicts next-month excess returns, and backtests market-neutral long-short portfolios net of trading costs.

The repo holds two models run through the same pipeline:

- **Ridge baseline**: a leak-free linear reference point that later models must beat
- **XGBoost benchmark**: gradient-boosted trees on the same universe, training windows and backtest, compared head-to-head with Ridge

## Pipeline

| Stage | Notebook | What it does |
|---|---|---|
| 1. Data preparation | [`01_data_preparation/01_Data_preparation_build_panel_universe_modeltable`](notebooks/01_data_preparation/01_Data_preparation_build_panel_universe_modeltable.ipynb) | Builds the stock-month panel (`permno` × month-end), filters the investable universe, and rank-normalises features cross-sectionally each month |
| 2. Model training & evaluation | [`02_model_training_evaluation/ridge`](notebooks/02_model_training_evaluation/ridge.ipynb) | Tunes the Ridge penalty on rolling validation years (2018–2020) by mean monthly rank IC, then predicts 2021–2026 out of sample |
| 3. Backtesting | [`03_backtesting/ridge_backtesting`](notebooks/03_backtesting/ridge_backtesting.ipynb) | Builds long-short portfolios from the predictions and evaluates them against the market, a cash + 4% benchmark, and trading costs |
| 4. Benchmark | [`04_benchmark/04_xgb_model_backtesting`](notebooks/04_benchmark/04_xgb_model_backtesting.ipynb) | Replaces Ridge with XGBoost, keeps every other step identical, and compares the two models side by side |

```
notebooks/
├── 01_data_preparation/             # shared by all models
│   └── 01_Data_preparation_build_panel_universe_modeltable.ipynb
├── 02_model_training_evaluation/
│   └── ridge.ipynb
├── 03_backtesting/
│   └── ridge_backtesting.ipynb
└── 04_benchmark/                    # XGBoost vs Ridge
    └── 04_xgb_model_backtesting.ipynb
```

### Data

- Firm characteristics from the hackathon dataset, based on the Jensen–Kelly–Pedersen (JKP) global factor data (CRSP/Compustat identifiers), January 2015 – August 2026
- 147 characteristics as features; the target is next-month excess return (`ret_exc_lead1m`)
- The data is licensed for the hackathon and **is not included** in this repo. Set `DATA_DIR` at the top of each notebook to the folder holding the files.

### Universe

Common stock, primary security, main exchange, non-missing market cap, price ≥ $5, not a nano cap, and no more than 40% of features missing. This leaves 376,013 stock-months.

Features are converted to cross-sectional percentile ranks each month, so each prediction uses only information available at that month-end. Ridge sets missing ranks to the median (0.5); XGBoost keeps them as missing and learns how to split on them.

### Models

**Ridge**

- Ridge regression on all 147 ranked features
- Penalty chosen by mean monthly Spearman IC on validation years 2018, 2019 and 2020, each with a 3-year training window. The best α varied by year (10,000, 1,000 and 100,000); α = 10,000 was used as the middle choice.

**XGBoost**

- Gradient-boosted regression trees on the same 147 features, missing values left as NaN
- Fixed hyperparameters, playing the same role as Ridge's fixed α: 1,000 trees, learning rate 0.03, max depth 3, `min_child_weight` 200, 80% row and column subsampling
- The tree count comes from an exploratory run (train 2015–2018, validate 2019–2020) in which validation IC was still rising at 1,000 trees

**Out of sample (both models):** for each year 2021–2026, train on the previous 3 years and predict every month of that year.

### Portfolios

| Portfolio | Construction |
|---|---|
| Decile long-short | Long top decile, short bottom decile, equal weight, dollar-neutral |
| 150/150 dollar-neutral | Long top 150, short bottom 150 predictions, equal weight |
| 150/150 beta-neutral | Same legs; leg weights set from 60-month betas shrunk toward 1, net exposure capped at ±50%, gross 200% |

Returns are labelled by the month in which they are earned. Cash collateral earns the 3-month T-bill rate (FRED `TB3MS`); the market is the S&P 500 total return index. Trading costs are half the estimated bid-ask spread (`bidaskhl_21d`) on each trade. The XGBoost notebook reuses the T-bill and market series saved by the Ridge backtest, so both models are measured against exactly the same benchmark data.

### Avoiding look-ahead in the backtest

At a month-end, the portfolio cannot know which stocks will have no return next month (for example, because they are delisted). So:

- **Model metrics** (IC, RMSE, R²) use only stock-months with a realised return, since a metric needs a target.
- **Portfolios** are ranked on **every** scored stock. A missing next-month return is filled with an assumed delisting return of −30% (Shumway, 1997). The last month (August 2026), whose next month has not happened yet, is excluded, leaving 67 portfolio months (February 2021 – August 2026).

## Results (out of sample, 2021–2026)

### Prediction quality

| Year | Ridge IC | XGBoost IC | Ridge RMSE | XGBoost RMSE | Ridge R² | XGBoost R² |
|---|---:|---:|---:|---:|---:|---:|
| 2021 | −0.168 | −0.127 | 0.139 | 0.149 | −0.020 | −0.168 |
| 2022 | 0.052 | −0.004 | 0.153 | 0.154 | −0.008 | −0.023 |
| 2023 | 0.028 | −0.027 | 0.145 | 0.147 | −0.006 | −0.033 |
| 2024 | 0.054 | 0.003 | 0.149 | 0.161 | −0.002 | −0.159 |
| 2025 | 0.032 | −0.004 | 0.151 | 0.157 | −0.001 | −0.082 |
| 2026 (Jan–Jul) | 0.042 | 0.037 | 0.170 | 0.170 | 0.007 | 0.003 |
| **2021–2026** | **0.004** | **−0.025** | **0.150** | **0.155** | **−0.005** | **−0.079** |

IC is the mean monthly Spearman rank correlation between predictions and realised returns. R² is measured against a forecast of zero, as in Gu, Kelly and Xiu (2020).

| | Ridge | XGBoost |
|---|---:|---:|
| ICIR (mean / std of monthly IC) | 0.03 | −0.21 |
| Months with IC > 0 | 61% | 36% |

On every prediction metric, XGBoost is weaker than Ridge.

### Portfolio performance (Feb 2021 – Aug 2026)

**Ridge**

| | Decile L/S | 150/150 dollar-neutral | 150/150 dollar-neutral, net of costs | 150/150 beta-neutral |
|---|---:|---:|---:|---:|
| Annual return | 3.4% | 2.3% | −9.1% | 2.0% |
| Annual volatility | 20.2% | 22.9% | 22.8% | 23.2% |
| Sharpe (vs T-bill) | 0.00 | −0.05 | −0.55 | −0.06 |
| IR (vs cash + 4%) | −0.20 | −0.22 | −0.73 | −0.23 |
| Max drawdown | −49.7% | −53.4% | −63.4% | −50.6% |
| Cumulative return | 7.8% | −1.9% | −48.3% | −3.6% |
| Market beta | 0.09 | 0.04 | 0.05 | −0.24 |
| Alpha (ann.), t-stat | −1.0% (−0.12) | −1.5% (−0.15) | −13.1% (−1.32) | 1.6% (0.16) |

**XGBoost**

| | Decile L/S | 150/150 dollar-neutral | 150/150 dollar-neutral, net of costs | 150/150 beta-neutral |
|---|---:|---:|---:|---:|
| Annual return | 8.8% | 14.0% | −2.3% | 12.9% |
| Annual volatility | 17.1% | 20.3% | 20.3% | 19.1% |
| Sharpe (vs T-bill) | 0.33 | 0.53 | −0.28 | 0.50 |
| IR (vs cash + 4%) | 0.09 | 0.33 | −0.48 | 0.29 |
| Max drawdown | −41.3% | −46.4% | −53.3% | −46.0% |
| Cumulative return | 50.9% | 94.9% | −21.6% | 85.1% |
| Market beta | 0.13 | 0.11 | – | −0.04 |
| Alpha (ann.), t-stat | 3.9% (0.53) | 9.3% (1.06) | – | 10.0% (1.20) |

### XGBoost vs Ridge: 150/150 dollar-neutral

| | Ridge | XGBoost |
|---|---:|---:|
| Gross IR (vs cash + 4%) | −0.22 | 0.33 |
| Net IR (vs cash + 4%) | −0.73 | −0.48 |
| Growth of $1, gross | $0.98 | $1.95 |
| Growth of $1, net of costs | $0.52 | $0.78 |
| Average monthly turnover | 166% | 215% |
| Average monthly cost | 0.95% | 1.36% |

Over the same period, $1 in the cash + 4% benchmark grew to $1.50. Neither model beats it after costs.

Gross return of the 150/150 dollar-neutral strategy by calendar year:

| Year | Ridge | XGBoost |
|---|---:|---:|
| 2021 (Feb–Dec) | −42.4% | −36.7% |
| 2022 | −4.2% | 10.9% |
| 2023 | 15.5% | 29.9% |
| 2024 | 18.1% | 2.2% |
| 2025 | 3.4% | 50.5% |
| 2026 (Jan–Aug) | 26.1% | 38.8% |

How similar are the two models?

| | Correlation |
|---|---:|
| Monthly rank correlation of predictions | 0.15 |
| Monthly IC, Ridge vs XGBoost | 0.60 |
| Monthly strategy returns (gross) | 0.45 |

### Which model is better?

There is no clear winner yet.

- **XGBoost wins on portfolio returns, Ridge wins on prediction quality.** XGBoost ranks the full cross-section worse (mean IC −0.025, positive in only 36% of months), but its 150/150 portfolio earns more. The portfolio uses only the 150 highest and 150 lowest predictions, so XGBoost may order the extremes better than the middle. The gap is not statistically meaningful, though: the gross alpha t-stat is 1.06.
- **The gross advantage depends on a single year.** XGBoost earned +50.5% in 2025 against Ridge's +3.4%. In 2024 it earned +2.2% against Ridge's +18.1%.
- **Trading costs absorb most of the difference.** XGBoost trades about 30% more, so its 12-point annual gross lead shrinks to about 7 points net, and both strategies lose money after costs.

### The 3-year rolling training window is the more likely problem

The bigger issue is likely the training window rather than the choice of model.

1. **Both models fail in the same year.** 2021 is the worst year for each: IC of −0.168 (Ridge) and −0.127 (XGBoost), gross strategy returns of −42% and −37%.
2. **The failures are shared even though the signals are not.** The two models' predictions have a rank correlation of only 0.15, yet their monthly ICs move together (correlation 0.60). When two different signals succeed and fail in the same months, the cause is more likely what they were trained on than how they model it.
3. **Changing only the training window flips the sign.** In an exploratory run with the same hyperparameters, XGBoost trained on 2015–2018 (expanding window) reached a 2021 IC of **+0.118**. Trained on 2018–2020 (the 3-year rolling window used here), its 2021 IC is **−0.127**. The model and test year are the same; only the training data differs.
4. **A 3-year window gives one extreme year a lot of weight.** The window that predicts 2021 covers 2018–2020, and a third of its 36 months is 2020: the COVID crash and the sharp rebound that followed. Relationships learned in that period appear to have reversed in 2021.
5. **Ridge's tuning shows the same instability.** The best α changed by a factor of 100 across validation years (1,000 to 100,000), which is what a short window that each new year can dominate would produce.

This is still a hypothesis. The evidence comes mostly from one test year, and Ridge has not yet been run on an expanding window. The test is to rerun both models with an expanding window that starts in 2015 and compare them again.

### Takeaways

- **The signal is weak and unstable for both models.** Neither model has a consistently positive IC, and both collapse in 2021.
- **The training window may matter more than the model.** With a 3-year rolling window, the year the model learns from can decide the sign of next year's signal. This needs to be settled before comparing models further.
- **XGBoost is not yet a clear improvement.** It earns more gross but ranks worse, its lead rests on one year, and it is not statistically significant.
- **Trading costs dominate.** Monthly turnover is 166% for Ridge and 215% for XGBoost, costing about 11% and 16% a year, enough to turn both strategies negative.
- **"Market-neutral" is not automatic.** Ridge's 12-month rolling beta for the dollar-neutral portfolio ranges from −0.81 to +0.80. The beta-neutral version has a −0.24 full-period beta and hits its −50% net-exposure cap; 27% of short-leg stocks are missing a 60-month beta, compared with 10% on the long leg.

## Next steps

- **Test the training window first.** Rerun Ridge and XGBoost with an expanding window starting in 2015, choosing hyperparameters on a held-out validation period, and compare them again. This separates the effect of the model from the effect of the window.
- **Lower turnover.** Add a buffer rule (for example, sell only when a stock leaves the top 200), smooth predictions over several months, or use a longer holding period. This is what decides whether either model is profitable after costs.
- **Blend the two models.** Their predictions are only weakly correlated (0.15), so a rank-average blend could be steadier than either alone, once each model is stable on its own.
- **Better risk control.** Neutralise sector and size exposures, and improve beta estimates for stocks with short histories.
- **Code structure.** Move shared functions (data split, training, portfolio construction) into a `src/` module used by all notebooks.

## How to run

1. Open a notebook in Colab with the badge at the top.
2. Mount Google Drive and set `DATA_DIR` to the folder with the hackathon data.
3. Run the notebooks in folder order: `01_data_preparation` → `02_model_training_evaluation` → `03_backtesting` → `04_benchmark`. The benchmark notebook reads `oos_ridge.parquet` and `returns_ridge.parquet`, which the Ridge backtest saves, so run that first.

Requirements: `pandas`, `numpy`, `scikit-learn`, `xgboost`, `statsmodels`, `matplotlib`, `yfinance`, `pyarrow`.
