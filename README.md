# Crypto Returns, Volatility & Moving-Average Backtest

Analysis of daily BTC, ETH and SOL prices (2022–2026) and a backtest of a 20/100-day
moving-average crossover strategy on BTC versus buy-and-hold.

## Key results
<!-- Paste your results table from section 6 and 2–3 sentences of findings. -->

| Metric | Buy & hold | MA 20/100 |
|---|---|---|
| Annual return | | |
| Annual volatility | | |
| Sharpe ratio | | |
| Max drawdown | | |

<!-- Add the equity-curve chart: save it with plt.savefig("equity.png") and link it here. -->

## What I did
- Pulled daily prices with `yfinance`; computed returns, annualized and rolling volatility, and correlations
- Backtested an MA crossover strategy with next-day execution (no lookahead bias)
- Compared risk-adjusted performance: Sharpe ratio and maximum drawdown

## Limitations
<!-- One asset, one parameter pair, transaction costs, past performance ≠ future. -->

## How to run
```
pip install yfinance pandas numpy matplotlib
jupyter notebook crypto_backtest.ipynb
```
