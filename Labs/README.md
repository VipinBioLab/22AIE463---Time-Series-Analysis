# 22AIE463 Time Series Analysis: Python Labs 1–3

Hands-on lab notebooks for the 2-hour weekly lab sessions, matching Lectures 1–3.
Each lab comes in two versions:

* `*_student.ipynb`: give this to students. Exercise cells contain `# TODO` for them to complete.
* `*_solutions.ipynb`: instructor copy, with every exercise solved and all outputs already shown.

| Lab | Goes with | Main activities | Time |
|---|---|---|---|
| Lab 1: Getting to Know Time Series | Lecture 1 | Load and plot with a date index; shuffle test (order matters); lag plot (dependence); resampling (time scale); seasonal plot of airline passengers; noise (dice vs Apple returns); rolling volatility; Nasdaq-100 vs VXN; crude oil | ~2 h |
| Lab 2: Mean, Autocovariance and Stationarity | Lecture 2 | Class examples in NumPy; write your own sample ACF; ensemble vs time averages with 5000 simulated paths; check weak stationarity for white noise, MA, random walk and trend; first-order stationarity histograms; weak-not-strict example; rolling checks, logs and differencing on airline data; rho_1 of MA(1) vs theta | ~2 h |
| Lab 3: Decomposition, Basic Models, ACF and PACF | Lecture 3 | Decomposition by hand and with `seasonal_decompose`; additive vs multiplicative; simulate the basic models; coin-toss wallet; AR(1) impulse response and formula check; AR(2) stationarity checker; ACF/PACF by hand and with statsmodels; "model detective" with four mystery series; lynx data | ~2 h |

## Setup
Python 3.9 or later with:
```
pip install numpy pandas matplotlib statsmodels jupyter
```
Keep the `data/` folder next to the notebooks. In Google Colab, upload the `data` folder through the Files panel before running.

## Data (in `data/`)
| File | Source |
|---|---|
| `yahoo_aapl.csv` | Apple daily closing price, 2018–2026, Yahoo Finance |
| `nasdaq100_vxn.csv` | Nasdaq-100 index and VXN, daily, 2010–2026, FRED |
| `crude_oil_wti.csv` | WTI crude oil, monthly, 1986–2026, FRED (MCOILWTICO) |
| `airline.csv` | International airline passengers, monthly, 1949–1960, Box et al. Series G |
| `nottem.csv` | Nottingham Castle monthly temperatures (°F), 1920–1939, R `datasets` |
| `lynx.csv` | Annual Canadian lynx trappings, 1821–1934, R `datasets` |

All random numbers use fixed seeds, so every student sees the same simulated series.
