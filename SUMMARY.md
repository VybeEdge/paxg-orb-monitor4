# PAXGUSD ORB - live forward-test summary
Last updated: 2026-12-24 02:41:23 UTC
**Walk-forward validated on PAXGUSD's own 7+ month history (70/30 train/test split): trend-following breakout entry with a chandelier trailing stop, up to 3 trades open at once. A holding-time-tiered trading cost is deducted from every trade at close (not a toggle) - 9% under 2h, 15% 2-8h, 25% 8h+, of the dollar amount risked - train +24.6% CAGR, test +39.7% CAGR, both net of that cost (max drawdown -17% to -27%, higher than a single-trade design since concurrent trades on the same instrument are correlated, not diversified). Paper trading only, no real money involved. Checked on a schedule (see workflow) - notification lag applies.**

**Tax note:** figures below are PRE-TAX. PAXGUSD here is a futures contract, not a spot crypto buy/sell, so per Delta Exchange's own guidance the flat 30% VDA tax + 1% TDS does NOT apply - F&O profit is taxed as regular income at your own income-tax slab rate instead, paid separately (via ITR), not deducted per trade. Not tax advice - consult a CA for your actual liability.

**Margin note:** each trade's position size (notional) averages ~89% of balance - that's the leveraged position's full value, not capital locked up. At ~10-20x leverage (Delta supports up to 100x on PAXGUSD), actual MARGIN locked per trade is only ~4-9% of balance, even with 3 trades open at once (~13-27% worst case) - set your leverage in that range on Delta when copying these paper trades to keep margin usage sane.
## Early-warning indicator accuracy
- Alerts fired: 18
- Resolved so far: 18 (followed by real breakout: 12, not followed: 6)
- Follow-through rate: 66.7%

## Trades (paper)
- Total: 74  |  Wins: 23  |  Losses: 51
- Win rate: 31.1%
- Total R: 17.13  |  Avg R/trade: 0.231
- Trades WITH a prior alert: 12, win rate 0.0%
- Trades WITHOUT a prior alert: 62, win rate 37.1%

## Simulated account balances (1% risk per trade, compounding)
Gross = same trades, as if no cut were ever charged. Net = what actually happened, cut deducted every close - the real number.

| Starting balance | Gross balance | Gross return | Net balance | Net return | Max drawdown | Trades | Win rate |
|---|---|---|---|---|---|---|---|
| $100 | $117.19 | +17.19% | $99.31 | -0.69% | -23.74% | 74 | 31.1% |
| $1,000 | $1,171.95 | +17.19% | $993.08 | -0.69% | -23.74% | 74 | 31.1% |
| $10,000 | $11,719.49 | +17.19% | $9,930.78 | -0.69% | -23.74% | 74 | 31.1% |
