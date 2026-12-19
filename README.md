# Stock Risk Tracker (SQL), in progress

This project uses SQL window functions to measure the returns and risk of two semiconductor stocks, NVIDIA (NVDA) and AMD, against the S&P 500 (SPY) as a market benchmark.

## Questions it will answer
- What was each stock's daily return?
- How does the price compare with its 20-day moving average?
- What was the highest price reached so far on each day?
- What was each stock's maximum drawdown (its biggest fall from a peak)?
- Which were each stock's best and worst days?
- How volatile was each stock compared with the market?

## SQL concepts practices 
- `LAG()` for daily returns
- `AVG() OVER (...)` for moving averages
- `MAX() OVER (...)` for running peaks and drawdown
- `RANK()` with `PARTITION BY` to rank days within each stock
- Building volatility from window averages (SQLite has no built-in standard deviation)

## Why it matters
Investors and lenders look beyond returns to how much risk was taken to earn them. Drawdown and volatility show how far an investment can fall and how bumpy the ride is, which matters for pricing, portfolio decisions and risk limits.

**Data:** Yahoo Finance daily adjusted closing prices (period to be confirmed when data is loaded).

*Data and queries coming soon.* :)

*ps. I compared the stock prices of Nvidia and AMD for my financial management class in the Fall semester of 2025. I mainly used Excel to create graphs and analyzed what I found from Yahoo. This time, I bring my old school project, using SQL to show how it works.* Can't wait to see the result!
