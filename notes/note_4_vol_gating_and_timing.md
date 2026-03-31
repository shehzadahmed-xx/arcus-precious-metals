# Note 4 — Vol Gating Filter & Time-of-Day Analysis

**Date:** March 14, 2026
**Script:** `research/a04_vol_gating.py`
**Config:** XAG buy=3.0%/sell=2.0%/EMA=150/VWAP=240m | PAXG buy=1.0%/sell=0.3%/EMA=200/VWAP=480m
**Sizing:** 5× leverage, $50 notional, $10 margin per trade

---

## 1. The Vol Gating Hypothesis

**Theory:** During low-volatility periods, the DC algorithm fires on noise rather than signal. A "vol gate" blocks entries when rolling volatility is below a threshold (T × median vol). This should improve win rate by avoiding trades in compressed, directionless markets.

**Precedent:** Crypto Note 3 tested vol gating on 28 crypto assets. It **failed** — crypto's high baseline volatility meant "low vol" periods were still high enough for signal quality. The DC mechanism already adapts implicitly by requiring a larger % move for entry.

**Hypothesis for precious metals:** Precious metals have much lower volatility (XAG 6.1%, PAXG 2.4% annualized daily). Low-vol compression periods may be more damaging here than in crypto.

---

## 2. Vol Gating Results

### Volatility Environment

| Asset | Median (Ann.) | P10 | P25 | P75 | P90 |
|-------|--------------|-----|-----|-----|-----|
| XAG (Silver) | **63.9%** | 7.9% | 29.4% | 102.4% | 177.8% |
| PAXG (Gold) | **24.9%** | 8.1% | 16.2% | 40.4% | 72.3% |

Note: These are _60-bar rolling annualized_ vols from 1-min bar log returns (×√525600). The high medians reflect intraday vol bursts — the 6.1%/2.4% daily figures are from close-to-close daily vol. The intraday microstructure is much more volatile.

### XAG — Vol Gate Makes Things Worse

| Threshold | Skipped | N | WR | PF | PnL |
|-----------|---------|---|----|----|-----|
| None (baseline) | 0 | 11 | 55% | 2.38 | **+$11.63** |
| T=0.25 | 0 | 11 | 55% | 2.38 | +$11.63 |
| T=0.50 | 1 | 11 | 55% | 2.13 | +$9.51 ↓ |
| T=0.75 | 1 | 11 | 55% | 2.13 | +$9.51 ↓ |
| T=1.00 | 4 | 9 | 56% | 2.34 | +$9.10 ↓ |
| T=1.25 | 5 | 9 | 56% | 2.07 | +$7.26 ↓ |

**Verdict: Vol gating hurts XAG.** Every threshold below baseline degrades PnL. The skipped trades tend to be **better** trades, not worse.

**Why?** The vol-at-entry analysis is decisive:
- Avg vol at **winning** entries: **110.0%** annualized
- Avg vol at **losing** entries: **120.1%** annualized
- Ratio: **0.92× (winners enter in LOWER vol)**

XAG's winning trades are entered in *slightly quieter* environments than losers. A vol gate that blocks low-vol entries would preferentially block winners. This is the **opposite** of the hypothesis.

### PAXG — Vol Gate Has Marginal Potential

| Threshold | Skipped | N | WR | PF | PnL |
|-----------|---------|---|----|----|-----|
| None (baseline) | 0 | 13 | 46% | 2.81 | **+$5.67** |
| T=0.75 | 1 | 12 | 50% | 3.15 | +$6.01 ↑ |
| T=1.00 | 9 | 11 | 27% | 1.63 | +$2.12 ↓ |
| T=1.25 | 13 | 7 | 43% | 3.25 | +$3.80 ↓ |

**Verdict: Vol gating has marginal potential for PAXG at T=0.75.** Skipping one low-vol entry improves PnL by $0.34 and win rate from 46% to 50%. But this is based on **N=12 vs N=13** — a single trade difference. Statistically meaningless.

At higher thresholds (T=1.00+), too many real trades get blocked. At T=1.25, we skip 13 of 20 potential entries, leaving only 7 trades. PnL drops from $5.67 to $3.80.

**Why PAXG is different from XAG:** Winners enter at HIGHER vol than losers (1.13×). The relationship exists but is weak. With only 6 winning trades total, the ratio is not statistically reliable.

### Vol Window Sensitivity

For both assets at T=0.50, different rolling windows (20/40/60/120/240 bars) produce essentially identical results. The vol gate is not sensitive to how far back we look. This suggests the vol signal itself isn't informative — it's not that we're computing it wrong, it's that intraday vol doesn't predict next-entry quality for these assets.

---

## 3. Conclusion on Vol Gating

**The vol gating filter does NOT help precious metals.** This confirms crypto Note 3's finding and extends it:

| Market | Vol Gating Result |
|--------|------------------|
| Crypto (28 assets, Note 3) | FAIL — no improvement |
| **XAG (silver)** | **FAIL — hurts performance** |
| **PAXG (gold)** | **NEUTRAL — marginal at T=0.75, not reliable** |
| **S&P 500 (461 stocks, Battery A03)** | **FAIL — hurts 77% of stocks** |

**Vol gating has now failed across ALL four markets tested.** The DC algorithm's buy threshold IS the vol gate — it only fires when price moves buy_threshold% from the local extreme, which inherently requires sufficient volatility. Adding an explicit vol gate is double-filtering.

**The reason vol gating fails:** The DC algorithm already *implicitly* vol-gates. A 3.0% buy threshold on silver means the algorithm only fires when there's a 3.0% directional move from the local extreme. In low-vol periods, this threshold is almost never crossed — so the DC mechanism self-filters without any explicit vol gate. Adding an explicit vol gate is **double-filtering the same signal**.

This is Note 10's Law 1 ("The edge is structural, not parametric") in action: the structure already handles what the filter tries to add.

---

## 4. Time-of-Day Analysis

### Trade Duration Profile

Both assets confirm the same pattern: **longer holds outperform shorter holds.**

**XAG Hold Time Buckets:**
| Bucket | N | WR | Avg PnL | Total PnL |
|--------|---|----|---------|-----------|
| 4–12h | 2 | 50% | -$1.18 | -$2.36 |
| 12–24h | 3 | 33% | -$0.70 | -$2.10 |
| 24–48h | 1 | 100% | +$2.08 | +$2.08 |
| 48h+ | 5 | 60% | +$2.80 | +$14.00 |

**PAXG Hold Time Buckets:**
| Bucket | N | WR | Avg PnL | Total PnL |
|--------|---|----|---------|-----------|
| 4–12h | 3 | 0% | -$0.55 | -$1.64 |
| 12–24h | 3 | 33% | -$0.20 | -$0.59 |
| 24–48h | 5 | 80% | +$1.16 | +$5.82 |
| 48h+ | 2 | 50% | +$1.04 | +$2.08 |

**Pattern:** Trades held less than 24 hours are net losers for both assets. Trades held 24–48 hours are the sweet spot (80% WR for PAXG, 100% for XAG in the small sample). Trades held 48h+ continue profiting.

**Interpretation:** The DC signal captures multi-day momentum/swing cycles. When the signal fires and the position is closed in the same day (<12h), it's almost always a premature exit on a real trend that hasn't developed yet — or a false signal in a choppy short-term window. The sell threshold (1.5–2.0% reversal for XAG, 0.3% for PAXG) correctly captures the exit from the multi-day trend when it happens.

**This is NOT a reason to override the sell mechanism.** The short-duration losing trades are part of the strategy design — they are the small losses that fund the long-duration winners. The W/L ratio (2.0× for XAG) exists because winners last longer and move further.

### Trading Session at Entry (UTC)

**XAG (Silver) — Session Analysis:**
| Session | N | WR | Total PnL |
|---------|---|----|---------|-|
| Asia (00–08) | 7 | 57% | **+$13.49** |
| London (08–12) | 3 | 33% | -$3.94 |
| New York (12–17) | 1 | 100% | +$2.08 |

**PAXG (Gold) — Session Analysis:**
| Session | N | WR | Total PnL |
|---------|---|----|---------|-|
| Asia (00–08) | 4 | **100%** | **+$4.35** |
| London (08–12) | 4 | 25% | +$0.97 |
| New York (12–17) | 3 | 33% | +$1.22 |
| NY/Asia overlap (17–00) | 2 | 0% | -$0.87 |

**Key finding: Asia session entries dominate.**

- XAG: 64% of trades enter during Asia hours (00–08 UTC), capturing 116% of total PnL ($13.49 of $11.63 final)
- PAXG: Asia entries are 100% winners, 4/4 correct calls, +$4.35 (while all other sessions combined: 2/9, +$0.32)

**Why Asia?** Precious metals follow global demand cycles:
- **Silver (XAG):** Asia hours = Chinese/Indian industrial and investment demand. Major silver demand comes from Asian manufacturing (electronics, solar panels). Large directional moves during Asia often reflect genuine demand flow, not speculation.
- **Gold (PAXG):** Asian central banks and retail buyers are the marginal buyers. Asian morning is when physical gold demand resets, setting the daily direction before London speculation.

London open (08–12 UTC) is consistently weak. This is when European traders enter and often fight against overnight Asian trends — creating noise and reversals.

**Can we use this?** Tempting, but with N=3–7 per session, this is **not statistically reliable** on 43 days of data. The pattern is directionally consistent with commodities microstructure theory, but requires 200+ days to test properly.

### Day of Week

| Asset | Best Day | Worst Day | Pattern |
|-------|----------|-----------|---------|
| XAG | Wed (+$6.46), Fri (+$5.45) | Mon (-$0.66) | Mid/end-week best |
| PAXG | Tue (+$2.97 from 2 trades) | Mon (-$0.89) | No clear pattern |

Monday is weakly negative for both assets. This could reflect position squaring after weekend, or is simply noise at this sample size.

---

## 5. What This Tells the Optimizer

### Do NOT add a vol gate filter
The vol gate does not help and hurts XAG. The DC algorithm already self-selects for volatility via its thresholds. No modification needed.

### Hold time signal exists but can't be directly exploited
The 24h+ pattern is real, but the sell mechanism already captures it naturally. The losing short-duration trades are structurally necessary — they are the small losses that clear false signals. Adding a "minimum hold time" would prevent exiting genuine losing trades.

### Asia session signal is promising but underpowered
With 43 days of data, this is a directional indicator, not actionable. After 90+ days, test whether a time-gating filter (only enter during Asia hours, 00–08 UTC) improves Sharpe. Theory supports it for precious metals. The cost: 36% of potential trades would be blocked.

---

## 6. Streak Analysis

| Asset | Max Win Streak | Max Loss Streak |
|-------|--------------|-----------------|
| XAG | 2 | 2 |
| PAXG | 3 | 3 |

No long streaks in either direction. The strategy doesn't cluster into long winning or losing runs — consistent with the W/L ratio story where each trade is relatively independent of the last. No cooldown filter needed.

---

## 7. Confirming Law 1: The Edge Is Already Structural

The vol gating failure is the third confirmation of Law 1 ("The edge is structural, not parametric"):

| Test | Result |
|------|--------|
| Crypto Note 3: vol gating | Failed — no improvement |
| Crypto Note 4: cooldown filter | Failed — reduces trades without improving quality |
| **Tick Data Note 4: vol gating** | **Failed — hurts XAG, neutral PAXG** |

The DC+VWAP-EMA structure already implicitly:
1. **Requires minimum move** (buy threshold = vol gate proxy)
2. **Requires trend confirmation** (local extreme tracking = momentum filter)
3. **Exits on reversal** (sell threshold = take-profit and stop-loss combined)

Every filter we add is trying to replicate what the structure already does. The optimizer's job is not to add filters — it's to **calibrate the threshold magnitudes** to match the asset's volatility scale.

---

## 8. Next Steps

- [ ] Note 5: Cost sensitivity sweep — how do fees affect each asset differently?
- [ ] Note 6: Shorting analysis — do short trades work on silver (violent selloffs) vs gold (safe-haven)?
- [ ] Note 7: XAG vs PAXG deep comparison — head-to-head behavioral analysis
- [ ] After 90 days: Revisit Asia session filter with statistical power
- [ ] After 90 days: Vol gating retest on PAXG with T=0.75 on larger sample
