# Quantitative Trading Pipeline – FIAM Hackathon 2026

An end-to-end, monthly cross-sectional equity pipeline built for the FIAM–McGill Asset Management Hackathon 2026. It builds an investable U.S. stock universe from firm characteristics, predicts next-month excess returns with a rolling Ridge model, and backtests market-neutral long-short portfolios net of trading costs.

This repo holds the **Ridge baseline**: a leak-free reference point that later models must beat.

## Pipeline

| Stage | Notebook | What it does |
|---|---|---|
| 1. Data preparation | [`01_data_preparation/01_Data_preparation_build_panel_universe_modeltable`](notebooks/01_data_preparation/01_Data_preparation_build_panel_universe_modeltable.ipynb) | Builds the stock-month panel (`permno` × month-end), filters the investable universe, and rank-normalises features cross-sectionally each month |
| 2. Model training & evaluation | [`02_model_training_evaluation/ridge`](notebooks/02_model_training_evaluation/ridge.ipynb) | Tunes the Ridge penalty on rolling validation years (2018–2020) by mean monthly rank IC, then predicts 2021–2026 out of sample |
| 3. Backtesting | [`03_backtesting/ridge_backtesting`](notebooks/03_backtesting/ridge_backtesting.ipynb) | Builds long-short portfolios from the predictions and evaluates them against the market, a cash + 4% benchmark, and trading costs |

```
notebooks/
├── 01_data_preparation/             # shared by all models
│   └── 01_Data_preparation_build_panel_universe_modeltable.ipynb
├── 02_model_training_evaluation/    # one notebook per model
│   └── ridge.ipynb
└── 03_backtesting/                  # one notebook per model
    └── ridge_backtesting.ipynb
```

New models (for example, tree-based models) get their own notebook in `02_model_training_evaluation/` and `03_backtesting/`, on the same universe and model table.

### Data

- Firm characteristics from the hackathon dataset, based on the Jensen–Kelly–Pedersen (JKP) global factor data (CRSP/Compustat identifiers), January 2015 – August 2026
- 147 characteristics as features; the target is next-month excess return (`ret_exc_lead1m`)
- The data is licensed for the hackathon and **is not included** in this repo. Set `DATA_DIR` at the top of each notebook to the folder holding the files.

### Universe

Common stock, primary security, main exchange, non-missing market cap, price ≥ $5, not a nano cap, and no more than 40% of features missing. This leaves 376,013 stock-months.

Features are converted to cross-sectional percentile ranks each month and missing values are set to the median rank (0.5), so each prediction uses only information available at that month-end.

### Model

- Ridge regression on all 147 ranked features
- Penalty chosen by mean monthly Spearman IC on validation years 2018, 2019 and 2020, each with a 3-year training window. The best α varied by year (10,000, 1,000 and 100,000); α = 10,000 was used as the middle choice.
- Out of sample: for each year 2021–2026, train on the previous 3 years and predict every month of that year

### Portfolios

| Portfolio | Construction |
|---|---|
| Decile long-short | Long top decile, short bottom decile, equal weight, dollar-neutral |
| 150/150 dollar-neutral | Long top 150, short bottom 150 predictions, equal weight |
| 150/150 beta-neutral | Same legs; leg weights set from 60-month betas shrunk toward 1, net exposure capped at ±50%, gross 200% |

Returns are labelled by the month in which they are earned. Cash collateral earns the 3-month T-bill rate (FRED `TB3MS`); the market is the S&P 500 total return index. Trading costs are half the estimated bid-ask spread (`bidaskhl_21d`) on each trade.

### Avoiding look-ahead in the backtest

At a month-end, the portfolio cannot know which stocks will have no return next month (for example, because they are delisted). So:

- **Model metrics** (IC, RMSE, R²) use only stock-months with a realised return, since a metric needs a target.
- **Portfolios** are ranked on **every** scored stock. A missing next-month return is filled with an assumed delisting return of −30% (Shumway, 1997). The last month (August 2026), whose next month has not happened yet, is excluded, leaving 67 portfolio months (February 2021 – August 2026).

## Results (out of sample, 2021–2026)

### Prediction quality

| Year | Mean monthly IC | RMSE | R² (OOS) |
|---|---:|---:|---:|
| 2021 | −0.168 | 0.139 | −0.020 |
| 2022 | 0.052 | 0.153 | −0.008 |
| 2023 | 0.028 | 0.145 | −0.006 |
| 2024 | 0.054 | 0.149 | −0.002 |
| 2025 | 0.032 | 0.151 | −0.001 |
| 2026 (Jan–Jul) | 0.042 | 0.170 | 0.007 |
| **2021–2026** | **0.004** | **0.150** | **−0.005** |

R² is measured against a forecast of zero, as in Gu, Kelly and Xiu (2020).

### Portfolio performance (Feb 2021 – Aug 2026)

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

Over the same period, $1 in the cash + 4% benchmark grew to $1.50. The 150/150 dollar-neutral strategy ended at $0.98 before costs and $0.52 after costs.

### Effect of the survivorship treatment

150/150 dollar-neutral, before costs:

| Treatment of missing next-month returns | Annual return | Sharpe | Cumulative return |
|---|---:|---:|---:|
| Drop before ranking (look-ahead) | 4.2% | 0.04 | 8.9% |
| Fill with 0% | 4.2% | 0.04 | 9.3% |
| Fill with −30% (used above) | 2.3% | −0.05 | −1.9% |

Missing returns are rare: a median of 0.4% of stocks per month, 696 stock-months in total. Even so, the delisting assumption decides whether the gross strategy makes or loses money.

### Takeaways

- **The signal is weak and unstable.** Mean IC is small and positive from 2022 onward, but strongly negative in 2021: a linear model trained on 2018–2020 ranked stocks the wrong way that year. Over the whole period, the mean IC is close to zero.
- **Trading costs dominate.** Re-ranking every month gives an average monthly turnover of 166%. Half-spread costs average 0.95% per month, about 11% a year, which turns a roughly flat strategy into a −48% cumulative loss.
- **Small data choices move the result.** How a few hundred missing returns are treated changes the gross annual return by about 2 percentage points.
- **"Market-neutral" is not automatic.** The 12-month rolling beta of the dollar-neutral portfolio ranges from −0.81 to +0.80. The beta-neutral version has a −0.24 full-period beta and hits its −50% net-exposure cap; 27% of short-leg stocks are missing a 60-month beta, compared with 10% on the long leg.

## Next steps

- **Tree-based models.** Test gradient-boosted trees (LightGBM / XGBoost) and random forests on the same universe, training windows and backtest, to see whether non-linearities and feature interactions improve IC and survive trading costs.
- **Lower turnover.** Add a buffer rule (for example, sell only when a stock leaves the top 200), smooth predictions over several months, or use a longer holding period.
- **Better risk control.** Neutralise sector and size exposures, and improve beta estimates for stocks with short histories.
- **Code structure.** Move shared functions (data split, training, portfolio construction) into a `src/` module used by all notebooks.

## How to run

1. Open a notebook in Colab with the badge at the top.
2. Mount Google Drive and set `DATA_DIR` to the folder with the hackathon data.
3. Run the notebooks in folder order: `01_data_preparation` → `02_model_training_evaluation` → `03_backtesting`.

Requirements: `pandas`, `numpy`, `scikit-learn`, `statsmodels`, `matplotlib`, `yfinance`, `pyarrow`.
