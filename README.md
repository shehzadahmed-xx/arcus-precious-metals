# Precious Metals Algorithmic Trading Research

**Study:** Cross-division validation of DC+VWAP-EMA framework on XAG (Silver) and PAXG (Gold)
**Assets:** XAGUSDT, PAXGUSDT
**Days:** 43
**Purpose:** Confirm strategy profiles discovered in crypto and equity studies apply across asset classes

## Key Findings

### XAG (Silver) — Trend Follower Profile
- Behaves like crypto assets
- Optimal parameters: high buy threshold, trend-following mode
- Win rate: ~55%, trades/year: ~100
- Buy/Sell ratio: ~1.4:1

### PAXG (Gold) — Swing Trader Profile
- Behaves like equity assets
- Optimal parameters: symmetric thresholds, mean-reversion mode
- Win rate: ~46%, trades/year: ~67
- Buy/Sell ratio: ~3.3:1

## The Cross-Division Pattern

The DC+VWAP-EMA framework adapts its behavioral regime to the data:
- **High volatility + trending →** Trend follower (crypto, XAG)
- **Low volatility + mean-reverting →** Swing trader (equities, PAXG)

This confirms the same mechanism works across crypto, equities, AND commodities — with different parameter regimes optimized for each.

## Contents

| File | Description |
|------|-------------|
| `paxg_grid_results.csv` | PAXG parameter grid search results |
| `xag_grid_results.csv` | XAG parameter grid search results |

## Conclusion

Silver follows the trend follower profile. Gold follows the swing trader profile. Both confirm the framework's adaptability. Early stage (43 days) — extend backtest for more confidence.

---
**Author:** Shehzad Ahmed  |  **Part of:** arcus-quant-fund research program
