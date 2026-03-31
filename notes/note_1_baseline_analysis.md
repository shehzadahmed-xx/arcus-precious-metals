# Note 1 — Precious Metals Tick Data: Baseline Analysis

**Date:** March 14, 2026
**Data:** 2 precious metal perpetual futures (XAGUSDT, PAXGUSDT), 43 days (Jan 29 – Mar 14, 2026)
**Ticks:** 11.3M (XAG) + 6.6M (PAXG) = **17.9M raw trades** → 63K 1-min bars per asset
**Grid:** 2,160 parameter combos per asset (buy×sell×ema×vwap)
**Signal:** raw ticks → 1-min OHLCV bars → VWAP(close, reset N) → EMA(VWAP) → DC logic
**Config:** Leverage 5× (changed from 10×), Position $50 notional ($10 margin), Fee 0.04%/side

> **Data density note:** This is the highest-resolution data in the entire research program. 17.9 million raw trades in 43 days means ~416K trades/day, capturing every microstructure pattern — session transitions, liquidity gaps, spread widening during Asia/London/NY handoffs, and intraday vol clustering. The 1-min bars are aggregated from this tick stream, preserving volume-weighted price discovery that aggregated data feeds miss. This tick-level richness also enabled the bug discoveries in Note 2 — the double-EMA and 10× position sizing errors were only visible because we could replay exact trade sequences through both bot and backtest code paths.

---

## 1. Cross-Asset Summary

| Metric | XAGUSDT (Silver) | PAXGUSDT (Gold) |
|--------|-----------------|-----------------|
| Price range | $64.67 – $121.62 | $4,460 – $5,586 |
| Annualized daily vol | **6.1%** | **2.4%** |
| Valid configs (≥5 trades) | 1,840 | 577 |
| % profitable configs | 65% | **84%** |
| Best PnL | **$+465** | $+233 |
| Avg PnL (all configs) | $+36 | **$+77** |
| Avg win rate | 40.4% | **56.3%** |
| Avg W/L ratio | **2.00×** | 1.94× |
| Avg hold time | 35.6h | 44.0h |
| Avg trades/week | 2.0 | 1.3 |

**Key insight:** XAG and PAXG exhibit fundamentally different trading profiles:
- **XAG** behaves like crypto: low win rate (40%), high W/L ratio (2.0×), more trades. Classic **trend-following** profile.
- **PAXG** behaves like equities: high win rate (56%), moderate W/L ratio (1.94×), fewer trades. Classic **swing trading** profile.

This mirrors Note 1 of S&P 500 research: same DC algorithm, different asset, different emergent behavior. XAG has 2.5× higher volatility than PAXG, driving more frequent but less reliable signals.

---

## 2. Parameter Analysis

### Buy Threshold — The Most Impactful Parameter

| Buy % | XAG avg PnL | XAG % profitable | PAXG avg PnL | PAXG % profitable |
|-------|------------|------------------|-------------|-------------------|
| 1.0% | **-$254** | 12% | +$48 | 72% |
| 1.5% | -$172 | 30% | +$56 | 75% |
| 2.0% | -$48 | 40% | +$87 | 86% |
| 2.5% | +$95 | 76% | **+$115** | **96%** |
| 3.0% | **+$142** | **89%** | +$98 | 96% |
| 3.5% | +$90 | 81% | +$65 | 90% |
| 5.0% | +$31 | 60% | -$36 | 11% |
| 8.0% | +$93 | 84% | N/A | N/A |

**Finding:** For XAG, buy 2.5–3.5% is the sweet spot (89% profitable). For PAXG, buy 2.0–3.0% dominates (86–96% profitable). Both assets agree: **buy thresholds below 2% are dangerous** (too many false entries) and above 5% generate too few trades for PAXG.

### Sell Threshold

| Sell % | XAG avg PnL | XAG % profitable | PAXG avg PnL | PAXG % profitable |
|--------|------------|------------------|-------------|-------------------|
| 0.30% | +$13 | 57% | +$67 | 75% |
| 0.50% | -$9 | 52% | **+$107** | **90%** |
| 1.00% | +$16 | 57% | +$80 | 92% |
| 1.50% | +$101 | 84% | +$36 | 75% |
| 2.00% | **+$141** | **91%** | +$100 | 100% |
| 2.50% | +$100 | 85% | N/A | N/A |
| 3.00% | +$37 | 66% | N/A | N/A |

**Finding:** XAG prefers wider sell (1.5–2.5%), PAXG prefers tighter sell (0.3–1.0%). This makes sense: XAG's higher vol means wider oscillations within trends, requiring more room before exiting. PAXG's lower vol means a 0.5% reversal is already significant.

### EMA Period

| EMA | XAG avg PnL | PAXG avg PnL |
|-----|------------|-------------|
| 100 | +$8 | +$56 |
| 150 | +$22 | +$70 |
| 200 | +$45 | +$88 |
| 227 | +$44 | +$93 |
| 300 | **+$63** | **+$101** |

**Finding:** Both assets perform better with longer EMAs (200–300). Longer EMAs mean slower signal, fewer false entries, more patience. Consistent with crypto note_1's finding that slow EMAs perform best in bear markets.

### VWAP Reset

| VWAP | XAG avg PnL | PAXG avg PnL |
|------|------------|-------------|
| 60m | +$39 | +$66 |
| 120m | +$14 | +$83 |
| 240m | +$45 | +$68 |
| 480m | **+$47** | **+$96** |

**Finding:** Longer VWAP resets (240–480m) perform best. This means the VWAP anchor works better when it incorporates more historical context. The 480m (8-hour) reset aligns with major trading session cycles.

---

## 3. Deployed vs Grid Best

### XAGUSDT
| Config | N | WR | PF | PnL | Gap |
|--------|---|----|----|-----|-----|
| **Deployed:** 2.5%/1.0%/ema200/vwap480m | 13 | 38.5% | 1.58 | **+$219** | baseline |
| **Grid best:** 3.0%/2.0%/ema150/vwap240m | 11 | 54.5% | 2.38 | **+$465** | +$246 |

The grid best is 2× better, but with 2 fewer trades. The deployed config is in the sweet spot and profitable.

### PAXGUSDT
| Config | N | WR | PF | PnL | Gap |
|--------|---|----|----|-----|-----|
| **Deployed:** 1.0%/0.3%/ema200/vwap480m | 13 | 46.2% | 2.81 | **+$227** | baseline |
| **Grid best:** 2.5%/1.0%/ema100/vwap60m | 6 | 66.7% | 10.14 | **+$233** | +$6 |

PAXG deployed is essentially at grid best PnL already (only $6 gap). The grid best has fewer trades (6 vs 13) and lower ema (100 vs 200) — less reliable. The deployed config is safer.

---

## 4. Walk-Forward Validation

### 14-day train / 7-day test windows

| Asset | Folds | OOS Profitable | OOS Total PnL | OOS Avg PnL/Fold |
|-------|-------|---------------|---------------|------------------|
| **XAG** | 4 | **4/4 (100%)** | **+$277** | +$69 |
| **PAXG** | 4 | 2/4 (50%) | -$1 | -$0.26 |

### 21-day train / 7-day test windows

| Asset | Folds | OOS Profitable | OOS Total PnL | OOS Avg PnL/Fold |
|-------|-------|---------------|---------------|------------------|
| XAG | 3 | 1/3 (33%) | -$141 | -$47 |
| PAXG | 3 | 1/3 (33%) | -$51 | -$17 |

**Key finding:** Short training windows (14 days) produce better OOS results than longer (21 days). This suggests the market regime changes frequently and parameters should adapt quickly. The 6-hour optimizer cycle on the server is well-suited for this.

**XAG walk-forward is strong** (100% OOS profitable with 14d train). **PAXG walk-forward is marginal** (50% OOS profitable) — this is the weaker asset with limited data.

### Parameter Stability Across Folds
XAG parameters vary significantly across folds (buy: 2.5–5.0%, sell: 1.5–3.0%, ema: 150–300). This confirms that **fixed parameters are fragile** and the optimizer needs to keep re-optimizing.

---

## 5. Parameter Stability (Perturbation Analysis)

### Deployed Configs: ±20% Parameter Perturbation

| Config | Profitable @ ±20% | Verdict |
|--------|-------------------|---------|
| XAG Deployed (2.5/1.0/200/480) | **16/16 (100%)** | ROBUST |
| PAXG Deployed (1.0/0.3/200/480) | **16/16 (100%)** | ROBUST |
| XAG Grid Best (3.0/2.0/150/240) | 14/16 (88%) | ROBUST |
| PAXG Grid Best (2.5/1.0/100/60) | 15/16 (94%) | ROBUST |

**All four configs survive ±20% perturbation.** The deployed configs are actually MORE robust (100%) than the grid bests (88–94%), which makes sense — the deployed configs sit in the center of the profitable zone, while grid bests can be on the edge of an optimal peak.

**Notable vulnerability:** XAG Grid Best's VWAP parameter is fragile — perturbing vwap=240 by just -10% (→216m) turns the +$465 into -$40. The deployed vwap=480 is much more stable (profitable at all perturbation levels).

---

## 6. Comparison to Crypto 1-Minute Research

| Dimension | Crypto 1-Min (28 assets) | Tick Data (2 assets) |
|-----------|-------------------------|----------------------|
| Win rate | 44% | XAG: 40%, PAXG: 56% |
| W/L ratio | 2.8× | 2.0× |
| Trades/year | ~130 | ~100 (XAG), ~67 (PAXG) |
| Buy/sell ratio | 4:1 (asymmetric) | XAG: ~2.5:1, PAXG: ~3.3:1 |
| Behavioral mode | Trend-following | XAG: trend, PAXG: swing |
| EMA sweet spot | 227 avg | 200–300 |
| VWAP sweet spot | Mixed | 240–480m |
| WF profitable% | 60%+ | XAG: 100% (14d), PAXG: 50% |

XAG behaves similarly to crypto (trend-following). PAXG is closer to equities (swing trading). Both confirm the core crypto research finding: DC+VWAP-EMA is a **general-purpose regime detector** that adapts to market microstructure.

---

## 7. Conclusions

### What Works
1. **Buy threshold is king** — the single most impactful parameter. Sweet spot: 2.5–3.0% for both assets.
2. **Longer EMAs and VWAP resets outperform** — patience pays. EMA 200–300, VWAP 240–480m.
3. **Deployed params are robust** — both survive ±20% perturbation at 100% profitability.
4. **Walk-forward works for XAG** (100% OOS profitable with 14d train).

### Concerns
1. **Only 43 days of data** — statistical power is limited. Minimum 5 trades per config gives wide confidence intervals.
2. **PAXG walk-forward is weak** (50% OOS) — the edge may not be reliable out-of-sample.
3. **Parameters are not stable across time** — walk-forward finds different optimal params per fold. Continuous re-optimization is essential.
4. **XAG grid best's VWAP is fragile** — the deployed config (vwap=480) is more robust than the grid best (vwap=240).

### Recommendations
1. **Keep XAG deployed params** (2.5/1.0/200/480) — robust, profitable, 100% WF.
2. **Keep PAXG deployed params** (1.0/0.3/200/480) — robust, profitable, but watch closely.
3. **Let optimizer run** — 6h cycle with quality gates will find better params when data supports it.
4. **Collect more data** — 43 days is barely enough. After 90+ days, re-run this full analysis.
5. **Consider updating XAG** — the grid best (3.0/2.0/150/240) is 2× better PnL, but wait for more data to confirm the edge is real.

---

## 8. Next Steps
- [x] Note 2: Position sizing bug, leverage analysis, production fixes
- [x] Note 3: Cross-division synthesis (crypto + equities + precious metals)
- [x] Note 4: Vol gating filter & time-of-day analysis
- [x] Note 5: Cross-division tests (shorting, cost sensitivity, session gating, Markov chain, threshold asymmetry)
- [ ] Note 6: XAG short-only with inverted DC parameters (separate bot analysis)
- [ ] Note 7: Leverage sweep — 3×, 5×, 7×, 10× modeling with liquidation risk
- [ ] Note 8: Full 90-day retest (Asia session filter, walk-forward with more folds)
