# PAXGUSD ORB - live forward-test summary
Last updated: 2026-12-03 12:51:42 UTC
**Walk-forward validated on PAXGUSD's own 7+ month history (70/30 train/test split): trend-following breakout entry with a chandelier trailing stop, up to 3 trades open at once. A holding-time-tiered trading cost is deducted from every trade at close (not a toggle) - 9% under 2h, 15% 2-8h, 25% 8h+, of the dollar amount risked - train +24.6% CAGR, test +39.7% CAGR, both net of that cost (max drawdown -17% to -27%, higher than a single-trade design since concurrent trades on the same instrument are correlated, not diversified). Paper trading only, no real money involved. Checked on a schedule (see workflow) - notification lag applies.**

**Tax note:** figures below are PRE-TAX. PAXGUSD here is a futures contract, not a spot crypto buy/sell, so per Delta Exchange's own guidance the flat 30% VDA tax + 1% TDS does NOT apply - F&O profit is taxed as regular income at your own income-tax slab rate instead, paid separately (via ITR), not deducted per trade. Not tax advice - consult a CA for your actual liability.

**Margin note:** each trade's position size (notional) averages ~89% of balance - that's the leveraged position's full value, not capital locked up. At ~10-20x leverage (Delta supports up to 100x on PAXGUSD), actual MARGIN locked per trade is only ~4-9% of balance, even with 3 trades open at once (~13-27% worst case) - set your leverage in that range on Delta when copying these paper trades to keep margin usage sane.
## Early-warning indicator accuracy
- Alerts fired: 15
- Resolved so far: 15 (followed by real breakout: 10, not followed: 5)
- Follow-through rate: 66.7%

## Trades (paper)
- Total: 65  |  Wins: 22  |  Losses: 43
- Win rate: 33.8%
- Total R: 22.12  |  Avg R/trade: 0.340
- Trades WITH a prior alert: 10, win rate 0.0%
- Trades WITHOUT a prior alert: 55, win rate 40.0%

## Simulated account balances (1% risk per trade, compounding)
Gross = same trades, as if no cut were ever charged. Net = what actually happened, cut deducted every close - the real number.

| Starting balance | Gross balance | Gross return | Net balance | Net return | Max drawdown | Trades | Win rate |
|---|---|---|---|---|---|---|---|
| $100 | $123.29 | +23.29% | $106.76 | +6.76% | -18.01% | 65 | 33.8% |
| $1,000 | $1,232.94 | +23.29% | $1,067.62 | +6.76% | -18.01% | 65 | 33.8% |
| $10,000 | $12,329.40 | +23.29% | $10,676.21 | +6.76% | -18.01% | 65 | 33.8% |
