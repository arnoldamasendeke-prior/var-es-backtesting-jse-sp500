# var-es-backtesting-jse-sp500
Value at Risk, Expected Shortfall and Backtesting for NPN.JO and a 60% JSE + 40% S&P 500 Portfolio
 VaR, Expected Shortfall & Backtesting

**Stock:** NPN.JO (Naspers)
**Portfolio:** 60% STX40.JO (JSE) + 40% ^GSPC (S&P 500)
**Period:** 2019 - 2026, 1785 trading days

## Results

| Asset | Hist VaR 95% | Param VaR 95% | MC VaR 95% | Backtest Breaches |
| :--- | :--- | :--- | :--- | :--- |
| NPN.JO | 3.75% | 4.21% | 4.23% | 63 / 89 expected (3.53%) |
| Portfolio | 1.50% | 2.36% | 2.37% | 28 / 89 expected (1.57%) |

## Key Findings
1. Diversification cut volatility from 2.59% to 1.46% and VaR from 3.75% to 1.50%.
2. Parametric and Monte Carlo VaR agree, Historical VaR is lower.
3. Both models are conservative in backtesting - they overestimate risk.
4. ES is larger than VaR, which is why banks use ES after 2008 (Basel III/IV).

## Data Cleaning
Initial portfolio VaR was 229% due to a Yahoo Finance bad tick / outlier.
Returns were clipped to +/-50% to remove the data error before calculation.

## How to Run
1. Open `VaR_Project.ipynb`
2. Run all cells
