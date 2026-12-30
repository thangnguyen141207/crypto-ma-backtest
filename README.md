# Crypto Trend-Following: Backtest & Robustness Study

Can a simple trend-following rule beat buying and holding Bitcoin, and is that result real or luck?
This project backtests a 20/100-day moving-average crossover on BTC (Jan 2022 – Nov 2026), then stress-tests it
across parameters, out-of-sample data, random-timing benchmarks and other assets.

**TL;DR**
- On BTC 2022–2026 the strategy beat buy-and-hold: Sharpe **0.37 vs 0.10**, max drawdown **−40% vs −67%**.
- The result holds across parameters: **23 of 24 moving-average pairs** beat buy-and-hold's Sharpe.
- Its most consistent benefit is **lower drawdowns**, seen on all 5 assets tested and in the out-of-sample period.
- But the edge in risk-adjusted return is **not statistically significant** (permutation test p = 0.17;
  the 95% bootstrap confidence interval for the Sharpe ratio includes 0), and it did not help on stock indices.

## Files
| File | Contents |
|---|---|
| `crypto_backtest.ipynb` | Part 1: data exploration and the original backtest |
| `robustness.ipynb` | Part 2: warm-up fix, parameter grid, out-of-sample test, significance tests, other assets |

## Part 1: Data exploration and backtest
Daily closing prices for BTC, ETH and SOL from Yahoo Finance (`yfinance`).

- **Volatility:** SOL is the most volatile coin (92% annualized), followed by ETH (68%) and BTC (50%).
- **Worst single days:** BTC fell 16.0% on 13 Jun 2022, when crypto lender Celsius froze withdrawals. SOL fell 42.3%
  and ETH 17.5% on 9 Nov 2022, during the collapse of the FTX exchange.
- **Correlation:** daily returns move closely together (BTC–ETH 0.84, BTC–SOL 0.75, ETH–SOL 0.75), and the 90-day
  BTC–ETH correlation stayed between 0.68 and 0.96, so holding all three coins gives limited diversification.

**Strategy:** hold BTC when the 20-day moving average is above the 100-day average, otherwise hold cash.
The signal is applied the next day (`shift(1)`) to avoid lookahead bias.

![Growth of $1: MA 20/100 strategy vs buy-and-hold (Part 1)](equity.png)

*Part 1's numbers (Sharpe 0.45) contained a warm-up bias: with data starting on 1 Jan 2022, the 100-day average did
not exist until April, so the strategy sat in cash during an early-2022 decline by accident. Part 2 fixes this.*

## Part 2: Robustness checks

### 1. Warm-up fix (corrected headline results)
Prices are downloaded from 2015 so the moving averages exist from day one; performance is still measured on
1 Jan 2022 – 30 Nov 2026.

| Metric | Buy & hold | MA 20/100 |
|---|---|---|
| Total return | +28.6% | +72.9% |
| Annual return | +5.2% | +11.8% |
| Annual volatility | 50.4% | 32.1% |
| Sharpe ratio | 0.10 | 0.37 |
| Max drawdown | −66.9% | −40.2% |

The fix lowered the Sharpe ratio from 0.45 to 0.37, but the strategy still clearly beat buy-and-hold. Most of the
gap comes from 2022: BTC fell about 64%, while the strategy held cash on 93% of days and lost 14%. Its own worst
drawdown (March–October 2024) came in a choppy market where the signal switched in and out several times.
Charging a 0.1% fee on each of its 22 position changes leaves the conclusion unchanged (Sharpe 0.35).

### 2. Parameter robustness
Sharpe ratio for 24 (fast, slow) moving-average pairs on BTC 2022–2026:

![Sharpe ratio by moving-average pair](heatmap.png)

23 of 24 pairs (96%) beat buy-and-hold's Sharpe of 0.10 (the exception is 50/100), so the result does not depend
on picking 20/100. Shorter fast averages (5–10 days) did best.

### 3. Out-of-sample test
Parameters were chosen on 2022–2024 only (best pair: 5/250), then tested on 2025–2026, a period the choice never saw.

| Test period 2025–2026 | Buy & hold | MA 5/250 |
|---|---|---|
| Total return | −36.3% | −13.3% |
| Sharpe ratio | −0.48 | −0.24 |
| Max drawdown | −53.1% | −28.7% |

BTC fell in the test period. The strategy also lost money, but far less, and its drawdown was roughly halved.

### 4. Is it skill or lucky timing?
- **Permutation test:** the strategy's own positions were shifted to 1,000 random points in time, keeping the same
  time in the market and holding lengths. 16.5% of these randomly timed strategies matched or beat its Sharpe
  (**p = 0.165**), above the usual 0.05 threshold.
- **Bootstrap:** resampling daily returns 1,000 times gives a 95% confidence interval for the Sharpe ratio of
  **[−0.54, 1.62]**, which includes 0.

![MA strategy vs 1,000 randomly timed strategies](permutation.png)

With under five years of very volatile data, the outperformance cannot be distinguished from luck at conventional
significance levels.

### 5. Other assets, 2016–2026

| Asset | Buy & hold Sharpe | MA 20/100 Sharpe | Buy & hold max DD | MA 20/100 max DD |
|---|---|---|---|---|
| BTC | 0.87 | 1.11 | −83% | −67% |
| ETH* | 0.24 | 0.45 | −94% | −72% |
| SPY (S&P 500) | 0.80 | 0.71 | −34% | −22% |
| QQQ (Nasdaq-100) | 0.82 | 0.71 | −35% | −29% |
| GLD (gold) | 0.69 | 0.77 | −35% | −21% |

\*ETH data starts in late 2017.

The strategy improved the Sharpe ratio for BTC, ETH and gold but lowered it for both stock indices. It reduced
the maximum drawdown on all five assets.

## Conclusions
1. **Risk reduction is the robust finding.** Trend-following cut the worst drawdown on every asset and in every
   period tested, including out-of-sample.
2. **Return improvement is not.** It beat buy-and-hold's Sharpe on crypto and gold but not on stock indices, and the
   BTC outperformance is not statistically significant (p = 0.165).
3. **Checking your own work matters.** A subtle warm-up bias had inflated the original Sharpe ratio by about 20%.

## Limitations
- Simplified execution: trades at the daily close, no slippage, and cash earns no interest
- The bootstrap resamples single days and ignores volatility clustering; a block bootstrap would be stricter
- Survivorship bias: the assets tested are ones that still exist and are widely traded
- Past performance does not guarantee future results

## How to run
```
pip install yfinance pandas numpy matplotlib notebook
jupyter notebook
```
Open `crypto_backtest.ipynb` (Part 1) or `robustness.ipynb` (Part 2) and run all cells.
