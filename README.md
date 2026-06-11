# Mean-Reversion Pairs Trading Strategy: S&P500 vs NASDAQ100

## Overview

This project implements a comprehensive **pairs trading strategy** between the S&P500 index (SPX) and the NASDAQ100 index (NDX) using statistical arbitrage techniques. The analysis covers daily closing price data from **January 1, 2020, to December 31, 2025**, capturing multiple market regimes: COVID-19 shock, quantitative easing recovery, Fed rate‑hike cycle, and the AI‑driven sector concentration.

The strategy consists of:
- Dynamic hedge ratio estimation via **Kalman filter**
- **Engle‑Granger cointegration test** on the spread
- **Ornstein‑Uhlenbeck (OU) process** modeling for mean‑reversion parameters
- **Probabilistic trading signal** with transaction cost adjustment
- **Hidden Markov Model (HMM)** for market regime detection to filter trades
- Full backtesting with performance metrics and risk statistics

---

## Methodology

### 1. Data Preparation
Two CSV files are loaded:
- `SP500_Daily_010120-311225.csv` – S&P500 daily closing prices
- `NASDAQCOM_Daily_010120-311225.csv` – NASDAQ100 daily closing prices

Both are merged on `observation_date` into a single DataFrame (`df_combined`).

### 2. Dynamic Hedge Ratio – Kalman Filter
The hedge ratio (beta) between NASDAQ100 (dependent) and S&P500 (independent) is estimated online using a state‑space Kalman filter.  
**Model:**  
- State vector: `[alpha, beta]`  
- State transition: random walk  
- Observation: `NASDAQCOM = alpha + beta * SP500 + noise`  

The filtered beta and alpha are used to compute the stationary spread:  
`Spread = NASDAQCOM - alpha - beta * SP500`

### 3. Cointegration Test (Engle‑Granger)
An **Augmented Dickey‑Fuller (ADF) test** is performed on the Kalman spread.  
- **Null hypothesis:** spread has a unit root (non‑stationary)  
- **Rejection (p < 0.05) confirms cointegration** between the two indices.

### 4. Lead‑Lag Analysis (Granger Causality)
Daily returns of S&P500 and NASDAQ100 are analyzed via:
- Cross‑correlation function
- Granger causality tests (up to 5 lags)

This determines which index leads price discovery and which leg should be traded for reversion.

### 5. Ornstein‑Uhlenbeck Process Modeling
The spread is assumed to follow an OU process:  
`dS_t = κ(θ – S_t)dt + σ dW_t`

Parameters are estimated via ordinary least squares (OLS) on the discrete‑time equation:  
`S_t = a + b S_{t-1} + ε`

From OLS coefficients:
- `κ = –ln(|b|) / dt` (mean‑reversion speed)
- `θ = a / (1 – b)` (long‑term mean)
- `σ_eq = √(MSE * 2κ / (1 – b²))` (equilibrium volatility)

### 6. Probabilistic Trading Signal
For each day, the conditional probability that the spread will move toward the long‑term mean over the next day is translated into an **expected Sharpe ratio**:

```
Expected return = (θ – S_now) * (1 – exp(–κ))
Conditional volatility = σ_eq * √( (1 – exp(–2κ)) / (2κ) )
Probabilistic Sharpe = Expected return / Conditional volatility
```

A trade is only entered when the absolute value of this ratio exceeds a cost threshold `λ = c / σ_eq`, where `c` is a fixed transaction cost.

### 7. Regime Detection – Hidden Markov Model (HMM)
A two‑state Gaussian HMM is fitted on the joint returns of both indices to identify **high‑volatility** and **low‑volatility** regimes.  
Trading signals are **filtered**: only executed when the market is in the low‑volatility regime. This avoids large drawdowns during turbulent periods.

### 8. Backtesting & Performance Metrics
The strategy trades the **lagging leg** (the one that Granger‑causes the other less). Position size is ±1 unit.  
Transaction costs include:
- Fixed cost per trade
- Variable impact proportional to spread volatility

Performance metrics calculated:
- Annualized return & volatility
- Sharpe & Sortino ratios
- Maximum drawdown & Calmar ratio

---

## Results Summary

| Metric                         | Original Strategy | HMM‑Filtered Strategy |
|--------------------------------|-------------------|------------------------|
| Annualized Return              | 4.04%             | 1.40%                  |
| Annualized Volatility          | 21.86%            | 14.54%                 |
| Sharpe Ratio                   | 0.18              | 0.10                   |
| Sortino Ratio                  | 0.29              | 0.13                   |
| Maximum Drawdown               | –39.24%           | –25.42%                |
| Calmar Ratio                   | 0.10              | 0.06                   |
| **Trade Entries**              | –                 | 510                    |
| **Active Days**                | –                 | 959                    |
| **Daily Win Rate**             | –                 | 46.19%                 |

**Key observations:**
- The HMM‑filtered strategy significantly reduces volatility and drawdown at the cost of lower absolute returns.
- Both strategies exhibit modest Sharpe ratios due to the small mean‑reversion drift and the chosen period that includes highly volatile regimes.
- The spread is **cointegrated** (ADF p‑value ≈ 0), confirming the validity of the pairs relationship.
- Granger causality tests do not show a clear unidirectional lead, suggesting the relationship is contemporaneous; the trade is executed on the less‑dominant leg (NASDAQ100) with symmetric entry rules.

---

## Dependencies

Install the required Python packages:

```bash
pip install pandas matplotlib statsmodels scikit-learn hmmlearn pykalman numpy scipy
```

All packages are available in a standard Python 3 environment (e.g., Google Colab).

---

## How to Run

1. **Place the data files** in the expected path:  
   `/content/drive/MyDrive/Cointegration_Dataset_ES_NQ/`  
   (If using Google Colab, mount your Google Drive first.)

2. **Execute the notebook cells sequentially.**  
   Each section is self‑contained and includes inline comments.

3. **Modify parameters** if desired:
   - `fixed_cost` – adjust transaction cost assumption
   - `variable_impact_factor` – adjust market impact
   - HMM `n_components` – change number of regimes
   - Kalman filter `transition_covariance` – adaptiveness of hedge ratio

4. **View outputs:** The notebook generates:
   - Time‑series plots of indices, hedge ratio, spread, trading signals, and regime states.
   - Performance comparison table and cumulative return chart.

---

## Conclusion

This project demonstrates a complete statistical arbitrage framework on two highly correlated equity indices. The dynamic hedge ratio via Kalman filter captures evolving relationships, while the OU process provides a probabilistic entry criterion. Adding an HMM regime filter greatly improves risk control, reducing drawdown and volatility. Although the raw return is lower, the filtered strategy is more suitable for practical trading where minimizing catastrophic losses is critical.

Future improvements could include:
- Incorporating intra‑day data for faster mean reversion
- Optimizing the cost threshold and variable impact parameters
- Using a multi‑regime HMM with more than two states
- Adding a stop‑loss mechanism based on spread volatility
