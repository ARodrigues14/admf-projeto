# Pair Trading Between an ETF and Its Constituent Stocks

Project for the **ADMF** course (Master's degree, 1st year, 2nd semester).

**Authors:** Afonso Rodrigues · António Sousa · David Ferreira

This project studies *pair trading* strategies between the **iShares Global Clean Energy Transition UCITS ETF (IQQH.DE)** and the stocks it holds. Candidate pairs are chosen using correlation, PCA and clustering (DBSCAN). For each pair, three trading strategies are built on the spread, each with a dynamic stop loss, and then backtested.

---

## Repository structure

| File | Description |
|---|---|
| [Notebook_Afonso_Antonio_David.ipynb](Notebook_Afonso_Antonio_David.ipynb) | Notebook with the full analysis: data, pair selection, models, stop loss and backtest |
| [Stocks_Afonso_Antonio_David.xlsx](Stocks_Afonso_Antonio_David.xlsx) | Daily closing prices for the ETF and its ~30 largest holdings (2023-01 to 2025-01) |
| [final_stats.json](final_stats.json) | Final backtest capital per pair and per strategy (see [Results](#results)) |
| [ADMF_Apresentacao.pdf](ADMF_Apresentacao.pdf) / [.pptx](ADMF_Apresentacao.pptx) | Project presentation |

---

## Data

- **ETF:** IQQH.DE (Xetra)
- **Universe:** the ~30 largest ETF holdings as of 31/12/2024, listed on several exchanges: NASDAQ/NYSE, Lisbon, Copenhagen, Madrid, London, Shanghai, Shenzhen, Tokyo, São Paulo, NSE (India), Toronto, Vienna and Switzerland. Examples include ENPH, FSLR, ORSTED.CO, VWS.CO, EDP.LS, EDPR.LS, IBE.MC and 601012.SS.
- **Period:** 2023-01-01 to 2025-01-01, daily closing prices.
- **Source:** Yahoo Finance (`yfinance`). The data was exported to Excel so the notebook does not depend on the API in case of failure.
- **Missing values:** each `NaN` is replaced by the mean of the 2 previous and 2 following values. If there are no valid neighbours, a 10-day rolling mean is used, and as a last resort the series' global mean.

---

## Methodology

### 1. Pair selection

1. Compute the **correlation matrix** across all assets.
2. Standardise the matrix (`StandardScaler`) and reduce it with **PCA**. Two components are enough to explain over 80 % of the variance.
3. Run **DBSCAN** (`eps=5`, `min_samples=2`) on the principal components and keep the assets that fall in the same cluster as IQQH.DE.
4. From those assets, pick the **10 most correlated** with the ETF:

| # | Ticker | Correlation | ADF p-value (spread) | Cointegration p-value |
|---|---|---|---|---|
| 1 | ENPH | 0.965 | 0.237 | **0.003** ✅ |
| 2 | NPI.TO | 0.923 | **0.016** ✅ | 0.100 |
| 3 | ORSTED.CO | 0.914 | 0.159 | 0.131 |
| 4 | 601012.SS | 0.900 | 0.523 | 0.282 |
| 5 | EDPR.LS | 0.899 | 0.426 | 0.321 |
| 6 | 600905.SS | 0.873 | 0.371 | **0.040** ✅ |
| 7 | EDP.LS | 0.801 | 0.169 | 0.314 |
| 8 | ORA | 0.778 | 0.533 | 0.595 |
| 9 | BLX.TO | 0.744 | 0.368 | 0.568 |
| 10 | VWS.CO | 0.633 | 0.854 | 0.699 |

The statistically strongest pair is **IQQH.DE / ENPH**: it has the highest correlation and is cointegrated.

### 2. Spread

The stock price is rescaled to start at the same value as the ETF. The spread is computed as a percentage:

```
spread = ((ETF − Stock_scaled) / (ETF + Stock_scaled)) × 100 + 100
```

Four charts are produced for each pair: normalised prices, spread with mean ±1 SD, linear regression on the 30-day moving average with ±1 SD bands, and RSI(14) of the spread.

> Most spreads are **not stationary**. So, besides classic mean reversion, a **linear regression on the moving average** was also tested. The idea is that the spread may rise or fall consistently and revert to the trend rather than to a fixed mean.

### 3. Features and Random Forest

The features computed on the spread are: `Spread`, `Z-Score` (window of 5), `Spread_MA`, `Spread_Std`, `RSI`, `rolling_z` (window of 30), `seasonal_z` (STL residuals with period 30), `diff_z`, `mod_z` (robust z-score using the MAD) and `ewma_z` (α = 0.3).

A `RandomForestClassifier` (1000 trees, `max_depth=5`) is trained for each of the three ways of labelling the spread:

| Model | Labelling rule | Classes | Accuracy |
|---|---|---|---|
| **Stationary** | Spread vs. global mean ±1 SD | 0 Short · 1 Slightly bullish · 2 Slightly bearish · 3 Long | 0.98 |
| **Linear Regression** | Spread vs. regression line ±1 SD of the residuals | same | 0.76 |
| **RSI** | RSI > 70 / < 30, with intermediate zones 55–70 and 30–45 | same + 4 Hold | 0.96 (0.93 with a time-based split) |

These results are for the IQQH.DE / ENPH pair, with an 80/20 train/test split (394/99 observations).

### 4. Dynamic stop loss

- The spread's **ATR** is computed over 30 periods, using |Δspread| as the *true range* and Wilder smoothing.
- `stopLoss_long  = 30-day min(spread) + ATR`
- `stopLoss_short = 30-day max(spread) − ATR`

The level follows the local extremes of the last 30 days and applies to both long and short positions.

### 5. Trading rules and backtest

| Strategy | Long entry | Short entry | Exit |
|---|---|---|---|
| **Stationary** | Spread crosses back above the −1 SD band | Spread crosses back below the +1 SD band | Crosses the mean, or stop loss |
| **Linear Regression** | Same, using the regression bands | Same, using the regression bands | Crosses the regression line, or stop loss |
| **RSI** | RSI drops below 30 | RSI rises above 70 | RSI crosses 45 (long) or 55 (short), or stop loss |

Backtest settings:

- Starting capital of **$10,000**.
- Each position holds *N* units of the ETF and *N/2* of the stock (2:1 ratio), with *N* ∈ {10, 20, 30, 40, 50}.
- Each trade's profit is added to capital when the position is closed.

For IQQH.DE / ENPH there were 6 entries with the stationary model, 19 with linear regression and 24 with RSI.

---

## Results

Average final capital (mean over the 5 position sizes) per pair and strategy, from [final_stats.json](final_stats.json):

| Pair (IQQH.DE /) | Stationary | Linear Regression | RSI |
|---|---|---|---|
| ENPH | $10,101 (+1.0 %) | $10,769 (+7.7 %) | **$11,475 (+14.7 %)** |
| NPI.TO | $10,035 (+0.3 %) | $9,982 (−0.2 %) | $10,093 (+0.9 %) |
| ORSTED.CO | $11,904 (+19.0 %) | **$12,831 (+28.3 %)** | $11,918 (+19.2 %) |
| 601012.SS | $10,225 (+2.2 %) | $10,235 (+2.4 %) | $10,165 (+1.7 %) |
| EDPR.LS | $10,054 (+0.5 %) | $10,067 (+0.7 %) | $10,010 (+0.1 %) |
| 600905.SS | $10,018 (+0.2 %) | $10,032 (+0.3 %) | $9,978 (−0.2 %) |
| EDP.LS | $9,997 (−0.0 %) | $10,044 (+0.4 %) | $10,020 (+0.2 %) |
| ORA | $9,638 (−3.6 %) | $10,116 (+1.2 %) | $10,010 (+0.1 %) |
| BLX.TO | $10,011 (+0.1 %) | $10,210 (+2.1 %) | $10,030 (+0.3 %) |
| VWS.CO | $9,912 (−0.9 %) | $10,009 (+0.1 %) | $10,620 (+6.2 %) |
| **Overall mean** | **$10,190** | **$10,430** | **$10,432** |

**Conclusions**

- Linear Regression and RSI perform similarly on average (about +4.3 %) and clearly beat the stationary approach (+1.9 %).
- The 3rd pair (**ORSTED.CO**) is the best by a wide margin, reaching +28.3 % with Linear Regression.
- On the statistically strongest pair (**ENPH**), **RSI** gives the largest gain (+14.7 %).
- The dynamic stop loss limits losses across all strategies.

---

## Limitations

- The Random Forest labels are derived from features that are also fed to the model (e.g. `Spread` and `RSI`), which inflates accuracy.
- A random train/test split on a time series can cause *look-ahead* bias. The time-based split (last 20 %) is the more reliable evaluation.
- The bands (mean, SD and regression) are computed over the full period, so the backtest is *in-sample*.
- The backtest ignores transaction costs, slippage, short-borrowing costs, and currency and time-zone differences between exchanges.

## Next steps

- Refine the Random Forest features and indicator selection.
- Predict the next day's spread value to reduce losses further.
- Test in real time with active risk controls.

---

## How to run

```bash
pip install pandas numpy yfinance scikit-learn statsmodels scipy matplotlib seaborn openpyxl curl_cffi
jupyter notebook Notebook_Afonso_Antonio_David.ipynb
```

1. Set `caminho_excel` in the data-loading cell to point to `Stocks_Afonso_Antonio_David.xlsx`.
2. Choose the pair to analyse with `s_par` (index 0–9 in the `pairs` list).
3. Run the cells in order. The last cells read [final_stats.json](final_stats.json) and plot the comparison across all pairs.
