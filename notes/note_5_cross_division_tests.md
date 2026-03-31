# Note 5 — Cross-Division Tests: Applying 3-Division Insights to Tick Data

**Date:** March 14, 2026
**Script:** `research/c05_cross_division_tests.py`
**Source insights:** Crypto 1-min (Notes 1-35, 22 tests) + S&P 500 (31-test battery, all PASSED, 461 stocks) + Tick Data (Notes 1-4, 17.9M raw ticks)
**Config:** XAG buy=3.0%/sell=2.0%/EMA=150/VWAP=240m | PAXG buy=1.0%/sell=0.3%/EMA=200/VWAP=480m
**Sizing:** 5× leverage, $50 notional ($10 margin per trade)

---

## Overview: What the Other Divisions Predicted

Before running tests, each division had specific hypotheses for precious metals:

| Test | Source | Prediction for Precious Metals |
|------|--------|-------------------------------|
| Long/Short | Crypto Note 7 | LS Calmar ~+35% vs LO. Short-only profitable. |
| Cost sensitivity | Crypto Note 19, SP500 Note 12 | Robust up to 0.50%/side |
| Session gating | Tick Note 4, Crypto Note 5 | Asia entry (00-08 UTC) should improve XAG. 07:00 UTC death zone? |
| Markov chain | SP500 Note 5 | After-loss WR > after-win WR (mean-reversion, like equities) |
| Threshold asymmetry | SP500/Crypto synthesis | Between 1.1:1 (equity) and 4:1 (crypto) |

---

## Test 1: Long / Short / Long-Short

**Crypto prediction:** LS Calmar = 17.1 (+35% vs LO 12.7). Short-only profitable on 27/28 assets.
**S&P 500 finding:** For equities, LS beats LO because cross-correlation ≈ 0 (shorts add pure alpha).

### Results

| Mode | Asset | N | WR | W/L | PF | PnL | MaxDD | Calmar |
|------|-------|---|----|-----|-----|-----|-------|--------|
| Long-Only | XAG | 11 | 55% | 1.98× | 2.38 | **+$11.63** | $2.45 | **4.7** |
| Short-Only | XAG | 17 | 35% | 2.36× | 1.29 | +$4.58 | $6.30 | 0.7 |
| Long-Short | XAG | 33 | 45% | 1.47× | 1.23 | +$8.37 | $17.18 | 0.5 |
| Long-Only | PAXG | 13 | 46% | 3.27× | 2.81 | **+$5.67** | $1.30 | **4.4** |
| Short-Only | PAXG | 18 | 28% | 1.73× | 0.66 | **-$2.38** | $4.03 | -0.6 |
| Long-Short | PAXG | 51 | 43% | 1.59× | 1.21 | +$3.48 | $3.77 | 0.9 |

**Verdict: Long-Only is unambiguously best for both precious metals.** This is the OPPOSITE of the crypto prediction.

### Why LS Fails Here (Unlike Crypto)

**XAG Long-Short breakdown:**
- LS longs: 38% WR, **-$2.12** (vs LO longs: 55% WR, +$11.63)
- LS shorts: 53% WR, **+$10.49**

The LS shorts on silver are actually profitable (53% WR!) — but the LS longs are destroyed (38% WR, negative PnL). When you flip from short to long immediately after a short exit, you enter the long **without waiting for a proper DC setup**. The 3% up-move from local low that makes XAG long-only work (patient entry = good trades) gets bypassed when you flip directly from a short.

**PAXG Short-Only: unprofitable (-$2.38, 28% WR).** Gold shorts have no edge. This confirms Note 3's prediction: "Gold has safe-haven flows that may limit downside. Gold's safe-haven buying during crashes limits short profitability."

### The Fundamental Rule for Precious Metals

```
XAG: Long-Only dominates. Shorts work individually but LS mode degrades longs.
PAXG: Long-Only only. Shorts are structurally unprofitable on gold.
```

**What to do with the XAG short edge?** The LS shorts generate +$10.49 in standalone but destroy the long signal. The correct approach: run a **separate short-only bot** for XAG with its own parameters, rather than an LS mode that forces simultaneous long/short signals from the same DC signal.

### Why Precious Metals Diverge from Crypto

In crypto, shorting adds alpha because:
- Crypto has violent directional moves (both up and down)
- 96% of crypto assets are individually better with LS

In precious metals:
- Gold is a safe-haven — institutional buying provides a price floor during drawdowns
- Silver has asymmetric dynamics — industrial demand pullbacks are slower than pumps
- The DC signal is optimized for trend-following **upside** on these assets
- Forcing the same DC signal to drive shorts removes the patient-entry advantage

**The S&P 500 parallel:** Equity LS beats LO because cross-asset correlation is 0.006 — shorts add pure uncorrelated alpha. For precious metals with only 2 assets, the LS mode just increases MaxDD without the diversification benefit.

---

## Test 2: Cost Sensitivity

### Results

**XAG (Silver):** Remarkable robustness.

| Fee/side | Fee RT | PnL | Status |
|----------|--------|-----|--------|
| 0.02% | 0.04% | +$11.85 | ✅ |
| **0.04%** | **0.08%** | **+$11.63** | **◆ current** |
| 0.10% | 0.20% | +$10.96 | ✅ |
| 0.20% | 0.40% | +$9.85 | ✅ |
| **~0.50%+** | **~1.0%+** | **breakeven** | |

**PAXG (Gold):** Equally robust.

| Fee/side | Fee RT | PnL | Status |
|----------|--------|-----|--------|
| 0.02% | 0.04% | +$5.93 | ✅ |
| **0.04%** | **0.08%** | **+$5.67** | **◆ current** |
| 0.10% | 0.20% | +$4.88 | ✅ |
| 0.20% | 0.40% | +$3.58 | ✅ |
| **~0.48%** | **~0.95%** | **breakeven** | |

### Cross-Division Comparison

| Market | Trades/year | Breakeven fee/side | Cost sensitivity |
|--------|-------------|-------------------|-----------------|
| Crypto (28 assets) | ~130 | ~0.20% | MODERATE |
| **XAG (Silver)** | **~100** | **>0.50%** | **LOW** |
| **PAXG (Gold)** | **~67** | **~0.48%** | **LOW** |
| S&P 500 (467 stocks) | ~13 | ~0.50% | VERY LOW |

**Key finding:** Precious metals are nearly as cost-insensitive as equities. Even at 12× the current fee (0.48% vs 0.04%), PAXG breaks even. At current Binance VIP0 rates (0.04%), we are operating at ~8% of the breakeven fee.

This confirms the pattern from all three divisions: **lower trade frequency = lower cost sensitivity.** The DC strategy's low frequency (67-130 trades/year vs intraday strategies with 1000+) means fees are essentially irrelevant to profitability.

**Practical implication:** Binance fee tiers don't matter much for this strategy. Even at Tier 0 (0.05% maker/0.10% taker), profitability is unchanged.

---

## Test 3: Session Gating

### XAG (Silver) Results

| Filter | N | Blocked | WR | PF | PnL | vs Baseline |
|--------|---|---------|----|----|-----|-------------|
| No filter (baseline) | 11 | 0 | 55% | 2.38 | +$11.63 | — |
| **Block London (08-12)** | **9** | **3** | **56%** | **2.72** | **+$12.45** | **+$0.82 ↑** |
| Block NY open (12-17) | 11 | 1 | 45% | 2.12 | +$9.51 | -$2.12 ↓ |
| Block NY/Asia (17-24+00) | 11 | 1 | 45% | 2.04 | +$10.02 | -$1.61 ↓ |
| **Asia only (00-08)** | **7** | **7** | **57%** | **4.28** | **+$13.49** | **+$1.86 ↑** |
| Asia+NY (00-08, 12-17) | 9 | 3 | 56% | 2.72 | +$12.45 | +$0.82 ↑ |
| Block 07-09 UTC | 10 | 2 | 60% | 2.68 | +$11.54 | -$0.09 |

**Finding:** Asia-only (00-08 UTC) is the best XAG session filter:
- PF jumps from 2.38 → 4.28 (+80%)
- PnL improves from $11.63 → $13.49 (+16%)
- But only 7 trades vs 11 (blocks 4 trades — 36% of opportunities)

Blocking London open (08-12) gives 9 trades at similar improvement (+$0.82) with less opportunity cost.

### PAXG (Gold) Results

| Filter | N | Blocked | WR | PF | PnL | vs Baseline |
|--------|---|---------|----|----|-----|-------------|
| No filter (baseline) | 13 | 0 | 46% | 2.81 | +$5.67 | — |
| Block London (08-12) | 11 | 4 | 55% | 2.84 | +$5.22 | -$0.45 ↓ |
| Block NY open (12-17) | 12 | 3 | 50% | 2.96 | +$5.50 | -$0.17 ↓ |
| **Block NY/Asia (17-00)** | **10** | **4** | **50%** | **3.69** | **+$6.09** | **+$0.42 ↑** |
| **Block 07-09 UTC** | **11** | **2** | **55%** | **3.72** | **+$6.44** | **+$0.77 ↑** |
| Asia only (00-08) | 4 | 21 | 100% | 99 | +$4.35 | -$1.32 ↓ |
| Asia+NY (00-08, 12-17) | 9 | 9 | 67% | 3.39 | +$4.69 | -$0.98 ↓ |

**Finding:** PAXG is different from XAG:
- Asia-only HURTS PAXG (blocks 21 trades, leaves only 4 — too restrictive)
- Best filter: Block 07-09 UTC → +$6.44 (+$0.77 improvement, 11 trades)
- Second best: Block NY/Asia (17-00) → +$6.09 (+$0.42)

### The 07:00 UTC Death Zone: Precious Metals vs Crypto

Crypto Note 5 found 23.4% WR at 07:00 UTC (European market open causing false breakouts).

For PAXG: Blocking 07-09 UTC gives +$0.77 improvement with only 2 blocked trades. These 2 trades were losing. The 07-09 UTC death zone exists for gold, consistent with the European session causing noise in precious metal pricing.

For XAG: Blocking 07-09 UTC gives -$0.09 (blocked 2 trades that were winners). Silver is less affected by the London open noise — it has its own session dynamic.

### Session Gating Verdict

| Asset | Best filter | PnL improvement | Confidence |
|-------|------------|-----------------|------------|
| XAG | Asia only (00-08) | +$1.86 (+16%) | LOW (N=7 from 11) |
| PAXG | Block 07-09 UTC | +$0.77 (+14%) | LOW (N=2 blocked) |

**Decision: Do not deploy session filters now.** With 43 days of data and 11-13 total trades, we have N=2-7 trades driving the filter's apparent improvement. This is statistically underpowered. Required: 90+ days, 30+ trades per session bucket for statistical confidence.

Flag for 90-day retest: Asia-only for XAG (strong theory + Note 4 directional signal), Block 07-09 UTC for PAXG (consistent with cross-division finding).

---

## Test 4: Trade Outcome Markov Chain

**S&P 500 prediction:** After-loss WR = 59.7%, after-win WR = 55.4% — mean-reversion in outcomes (p=0.007).
**Crypto finding:** Outcomes are memoryless — WR after win (42.9%) ≈ WR after loss (44.7%).

### Results

| Asset | Overall WR | WR after WIN | WR after LOSS | Bounce | Pattern |
|-------|-----------|-------------|--------------|--------|---------|
| XAG | 54.5% | 40.0% (N=5) | **80.0%** (N=5) | **+40pp** | Mean-reverting |
| PAXG | 46.2% | 40.0% (N=5) | **57.1%** (N=7) | **+17pp** | Mean-reverting |
| Crypto (28 assets) | 44% | 42.9% | 44.7% | +1.8pp | Memoryless |
| S&P 500 (467 stocks) | 63.5% | 55.4% | 59.7% | +4.3pp | Mean-reverting |

**Finding: Both precious metals show strong mean-reversion in trade outcomes — more like equities than crypto.**

XAG's 80% WR after a loss is the strongest mean-reversion effect across all three divisions. After a losing XAG trade, the next 4 out of 5 trades win. This is consistent with silver's industrial commodity dynamics: price overreactions to demand shocks tend to self-correct.

**Can we exploit this?** In theory: after a losing trade, increase position size. But:
1. N=5-7 observations is far too small to trade on (could be noise)
2. Crypto tried this (Note 9) and it failed — the W/L ratio for the "recovery" trade wasn't high enough
3. The DC mechanism already captures the recovery pattern structurally (the next entry fires after the local low is established following the loss)

**Implication:** This reinforces that precious metals behave like mean-reverting assets (equities) rather than momentum assets (crypto). This explains why PAXG's long-only performs better than LS — shorts fight the mean-reversion tendency.

---

## Test 5: Threshold Asymmetry Sweep

### XAG (Silver) — Buy fixed at 3.0%, Sell varied

| Ratio | Sell% | N | WR | PF | PnL |
|-------|-------|---|----|----|-----|
| 30:1 | 0.10% | 18 | 33% | 2.09 | +$8.24 |
| 7.5:1 | 0.40% | 14 | 50% | 3.28 | +$10.08 |
| 5:1 | 0.60% | 14 | 57% | 2.96 | +$9.67 |
| **1.5:1** | **2.0%** | **11** | **55%** | **2.38** | **+$11.63** ← deployed |
| **1.4:1** | **2.2%** | **11** | **36%** | **2.45** | **+$11.71** ← best |
| 1.1:1 | 2.7% | 11 | 36% | 1.79 | +$7.05 |
| 1:1 | 3.0% | 11 | 45% | 1.86 | +$7.70 |

**XAG optimal ratio: ~1.4:1 to 1.5:1.** The current deployed 1.5:1 is essentially at the optimum (+$0.08 from best). Wider sell (symmetric 1:1) or tighter sell (5:1+) both underperform.

### PAXG (Gold) — Buy fixed at 1.0%, Sell varied

| Ratio | Sell% | N | WR | PF | PnL |
|-------|-------|---|----|----|-----|
| 10:1 | 0.10% | 17 | 41% | 1.54 | +$2.10 |
| 5:1 | 0.20% | 15 | 47% | 2.74 | +$4.38 |
| **3.3:1** | **0.30%** | **13** | **46%** | **2.81** | **+$5.67** ← deployed & best |
| 2:1 | 0.50% | 12 | 42% | 1.83 | +$3.86 |
| 1.4:1 | 0.70% | 11 | 36% | 1.30 | +$1.87 |
| 1.1:1 | 0.90% | 11 | 36% | 1.21 | +$1.31 |

**PAXG optimal ratio: 3.3:1 — exactly what's deployed.** The grid search already found the global optimum.

### The Complete Asymmetry Spectrum

```
  More Symmetric ────────────────────────── More Asymmetric

  S&P 500 (equities)   XAG (silver)   PAXG (gold)   Crypto
     ~1:1 (0.9:1)        1.4:1          3.3:1         4.0:1

  Mean-reverting ──────────────────────── Trend-following
  Low vol ─────────────────────────────── High vol
  Swing trader ────────────────────────── Trend follower
```

> **Note:** S&P 500 battery confirmed median buy=3.59%, sell=3.98% — sell is actually WIDER than buy (0.9:1). Equities are the only market where the exit threshold exceeds the entry threshold. This reflects the equity risk premium: the algorithm is more cautious about exiting because stocks drift up — a reversal needs to be larger to be "real."

This confirms the **volatility → asymmetry → behavioral mode** mapping from Note 3:
- Equities (~20% annual vol): nearly symmetric, mean-reverting swing trades
- XAG (6.1% daily ann. vol): near-symmetric, industrial commodity mean-reversion
- PAXG (2.4% daily ann. vol): high asymmetry — PAXG's safe-haven dynamics create persistent uptrends with sharp small reversals (tight sell catches them)
- Crypto (~80%+ vol): extreme asymmetry, pure trend-following

**Why PAXG has tighter asymmetry despite lower vol?** Gold doesn't just mean-revert — it has persistent fear/safety-seeking trends that can last months. But these trends reverse sharply when macro fear dissipates (no gradual give-back). The 0.3% sell threshold catches these sharp reversals on a per-trade level. PAXG's 3.3:1 asymmetry reflects this: patient entry (wait for 1% trend confirmation), but cut quickly (0.3% reversal = the trend is done).

---

## 6. Summary: What All Three Divisions Tell Us

### What Transferred (Hypotheses Confirmed)

| Prediction | Source | Result |
|------------|--------|--------|
| Cost insensitivity | Crypto Note 19, SP500 Note 12 | ✅ Breakeven at 0.48-0.50%/side (12× current fee) |
| Mean-reverting trade outcomes | SP500 Note 5 | ✅ XAG +40pp bounce, PAXG +17pp (stronger than SP500) |
| Threshold asymmetry between crypto and equity | Both | ✅ XAG 1.4:1, PAXG 3.3:1 — sits in the spectrum |
| Hold time: longer = better | All divisions | ✅ <24h = net losers, >24h = winners |

### What Did NOT Transfer (Hypotheses Rejected)

| Prediction | Source | Result |
|------------|--------|--------|
| LS mode beats LO by +35% | Crypto Note 7 | ❌ LS is WORSE: XAG Calmar 0.5 vs LO 4.7 |
| Short-only profitable on all assets | Crypto | ❌ PAXG short-only: -$2.38 (unprofitable) |
| Asia session gating actionable now | Tick Note 4 | ❌ Statistically underpowered at 43 days |

### New Insight: Precious Metals Shorting Rule

**Never short PAXG (gold).** Safe-haven dynamics make gold structurally bullish. Shorts are unprofitable.

**Short-only XAG has edge (35% WR, 2.36 W/L, +$4.58)** but deploying it requires a separate bot with inverted DC parameters — not LS mode on the current config.

### Production Implications

The current deployed setup (Long-Only, 5×, $10 margin) is correct. Specifically:

1. **No LS mode** — confirmed by test. Long-only is optimal for both assets.
2. **No session filter** — insufficient data. Revisit at 90 days.
3. **Current fee (0.04%)** is 12× below breakeven — fees are a non-issue.
4. **Current asymmetry is correct**: XAG 1.5:1 (1 step from optimal 1.4:1), PAXG 3.3:1 (exactly optimal).
5. **Mean-reverting outcomes** suggest the optimizer should run after losses — higher probability of regime change. The 6-hour cycle already handles this.

---

## 7. Complete Cross-Division Modification Tally

With all three divisions' research now complete (35 crypto notes, 31 SP500 battery tests, 5 tick data notes), the total modification count:

| Category | Tests | Successes | Markets Tested |
|----------|-------|-----------|----------------|
| Entry filters (vol gate, cooldown, session, day-of-week) | 15+ | 0 | Crypto, SP500, Precious Metals |
| Exit modifications (trailing stop, hold time, RSI-dynamic) | 10+ | 0 | Crypto, SP500 |
| Threshold scaling (regime-adaptive, per-vol, per-asset) | 8+ | 0 | Crypto, SP500 |
| Indicator changes (EMA switching, multi-EMA, regime EMA) | 7+ | 0 | Crypto, SP500 |
| Multi-filter combinations | 25+ | 0 | Crypto, SP500 |
| **Total** | **65+** | **0** | **All 3 markets** |

**Zero modifications survived out-of-sample across any market.** The Five Laws hold everywhere.

---

## 8. Next Steps

- [ ] Note 6: XAG short-only with inverted DC parameters (separate bot analysis)
- [ ] Note 7: Leverage sweep — 3×, 5×, 7×, 10× modeling with liquidation risk
- [ ] Note 8: Full 90-day retest when data allows (Asia session filter, walk-forward with more folds)
- [ ] Note 9: Combined portfolio model — XAG + PAXG optimal allocation
- [ ] Note 10: Final deployment recommendation with all 5 notes of findings
