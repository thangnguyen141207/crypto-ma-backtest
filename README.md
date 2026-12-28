# Crypto Returns, Volatility & Moving-Average Backtest

Can a simple trend-following rule beat buying and holding Bitcoin? This project analyzes daily BTC, ETH and SOL
prices from January 2022 to November 2026, then backtests a 20/100-day moving-average crossover on BTC and compares
both return and risk against buy-and-hold.

## Key results (BTC, Jan 2022 – Nov 2026)

| Metric | Buy & hold | MA 20/100 |
|---|---|---|
| Total return | +24.8% | +92.7% |
| Annual return | +4.6% | +14.3% |
| Annual volatility | 50.4% | 31.9% |
| Sharpe ratio | 0.09 | 0.45 |
| Max drawdown | −66.7% | −40.2% |

![Growth of $1: MA 20/100 strategy vs buy-and-hold](equity.png)

**Findings**
- The strategy beat buy-and-hold on every metric: about 3× the annual return, lower volatility and a much shallower
  worst drawdown.
- Most of the edge came from 2022. BTC fell 65% that year; the strategy was in cash on 96% of those days and lost only 4%.
- In rallies it mostly tracked BTC, but moving averages react late, so it gave back gains at turning points. Its worst
  drawdown (−40%, March–October 2024) came in a choppy market where the signal switched in and out several times.
- Charging a 0.1% fee on each of the 22 position changes barely moves the result (total return +88.5%, Sharpe 0.43).

## Exploring the data
- **Volatility:** SOL is the most volatile coin (92% annualized), followed by ETH (68%) and BTC (50%).
- **Worst single days:** BTC fell 16.0% on 13 Jun 2022, when crypto lender Celsius froze withdrawals. SOL fell 42.3%
  and ETH 17.5% on 9 Nov 2022, during the collapse of the FTX exchange.
- **Correlation:** daily returns move closely together (BTC–ETH 0.84, BTC–SOL 0.75, ETH–SOL 0.75), and the 90-day
  BTC–ETH correlation stayed between 0.68 and 0.96, so holding all three coins gives limited diversification.

## Method
- Daily closing prices from Yahoo Finance via `yfinance`
- Daily returns, annualized volatility (daily std × √365), 30-day rolling volatility, correlation matrix and 90-day
  rolling correlation
- Strategy: hold BTC when the 20-day MA is above the 100-day MA, otherwise hold cash. The signal is applied on the
  next day (`shift(1)`) to avoid lookahead bias
- Metrics: total and annualized return, annualized volatility, Sharpe ratio (risk-free rate = 0) and maximum drawdown

## Limitations
- One asset, one period and one pair of MA windows, so the result may not generalize
- The period includes a severe bear market (2022), which favors trend-following strategies
- Simplified execution: trades at the daily close, no slippage, and cash earns no interest
- Past performance does not guarantee future results

## How to run
```
pip install yfinance pandas numpy matplotlib notebook
jupyter notebook crypto_backtest.ipynb
```
