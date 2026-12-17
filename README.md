# Nifty 50 Moving Average Backtest

**Question:** Does a 20/50-day moving average rule beat buying and holding Nifty 50?

**Method:** Daily Yahoo Finance data, 2022 to December 2026. Hold Nifty when the 20-day average is above the 50-day average, otherwise stay in cash. Signals apply the next day. Cost: 0.1% per trade.

| | Buy and hold | Strategy |
|---|---|---|
| Total return | 54.04% | 14.82% |
| Worst fall | -15.77% | -11.57% |
| Sharpe ratio | 0.75 | 0.35 |

![Growth chart](chart.png)

**Conclusion:** The rule had a smaller worst fall but earned much less, with a lower Sharpe ratio.

**Limitations:** One index, one rule, one period. No interest on cash, no dividends, and the risk-free rate is ignored.
