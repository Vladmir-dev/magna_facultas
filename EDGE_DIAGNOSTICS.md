# Edge Diagnostics — Three Rejected Strategies

**Scope:** cross-study post-mortem of the pullback, volatility-breakout, and
cross-sectional-momentum studies, plus an independent execution-economics
audit. This document is diagnostic only. It does not reopen, rescue, or retune
any closed study, and it does not use any sealed test data.

**Date:** 2026-12-02

**Status of the three studies:** all closed as rejected. Pullback was never
formally pre-registered or sealed; breakout and cross-sectional momentum have
frozen manifests and permanent closure tags.

---

## 0. Bottom line

All three strategies failed for the same underlying reason, but the cost
geometry made them fail at very different speeds:

1. **The gross edge was never large enough.** Measured per dollar of traded
   notional, the best frictionless edge in any study was roughly **1–7 basis
   points**. The round-trip cost hurdle was **7.5–16 bp**. The edge did not
   cover the hurdle in a single study.
2. **Costs were fatal where turnover was high, but costs were not the only
   cause.** Breakout had the highest cost drag (~0.45–0.50R per trade) and the
   fastest decay. Cross-sectional momentum had a positive gross edge in one
   variant (M05, +4.1 bp) but paid 16 bp to trade it. Pullback had low cost
   drag (~0.05–0.07R) and still made nothing, because its gross edge was
   approximately zero.
3. **The sizing logic created a capital-efficiency trap.** Cross-sectional
   momentum risk-sized each leg to ~2% of equity, so the book deployed only
   ~10% of capital and the 1% portfolio risk cap bound before the 1.0× gross
   leverage target was reached. Breakout and pullback deployed more notional
   per trade but were in the market only 1.6–37% of the time.
4. **The execution assumptions were not comparable across studies.** The
   pullback study used a 0.0375%/side fee, no slippage, no spread, no funding,
   and filled at the signal bar's close. The other two used 0.05%/side taker,
   0.02%/side slippage, 1 bp/side spread, actual funding, and next-bar fills.
   On a harmonised cost model, pullback v1 goes from −$191 to about −$445.

**Implication for Project 04:** the next programme must start from a gross
edge that is demonstrably larger than the cost hurdle, measured in the same
units as the cost, before any strategy code is written. Funding/basis and
order-flow are plausible because they are not simple price-direction bets, but
they still have to clear the same hurdle.

---

## 1. Evidence base

| Study | Code / record | Instrument | Period | Trades | Status |
|---|---|---|---:|---:|---|
| Pullback swing v1 | `maxima/lab/pullback_swing_1h.py` | BTCUSDT perp, 1H | 2023-01-03 → 2026-10-13 | 220 | rejected, in-sample only |
| Pullback swing v2 | `maxima/lab/pullback_swing_1h_v2.py` | BTCUSDT perp, 1H | 2023-01-03 → 2026-10-13 | 27 | rejected, in-sample only |
| Volatility breakout | `volatility_breakout/` | BTCUSDT perp, 15m | 2023-11-01 → 2026-10-31 | 1,425–3,719 | rejected at dev; test sealed |
| Cross-sectional momentum | `cross_sectional_momentum/` | 46 USDT-M perps, 4H/1H | 2023-11-01 → 2025-08-19 | 1,304–2,703 | rejected at dev; test sealed |

The aggregates in this document were recomputed directly from the per-trade
logs (`trades.csv`), not copied from the summary reports. The per-trade files
carry the raw price PnL, slippage, spread, fees, funding, risk cash, notional,
and holding time separately, so the cost attribution is auditable.

**Representative configurations used below**

- Pullback v1: 1.5% risk, 2.3 ATR stop, 3.0 ATR partial, 3.5 ATR trail.
- Pullback v2: same skeleton, stricter entry filters and anti-overtrade rule.
- Breakout E01: Donchian breakout only, 1.5 ATR stop, 3.0 ATR target.
- Breakout E02: compression + breakout, same exit geometry.
- Breakout E05_S30: E02 filters, 3.0 ATR stop / 6.0 ATR target (best dev grid).
- CSM M05: 24h rebalance, 7d vol-normalised momentum (best CSM variant).
- CSM M01: 12h rebalance, 7d raw relative momentum (reference).
- CSM M06: long-only variant (same long-leg gross).

---

## 2. Headline comparison

Dollar figures are on the study's own starting equity of $1,000. They are not
directly comparable across studies because position sizing, period length, and
capital deployment differ; the normalised metrics in §3–§5 are the correct
comparison.

| Study / config | Trades | Gross PnL | Total cost | Net PnL | Net return | PF | Max DD | Avg hold | Time in market |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Pullback v1 | 220 | **+$33.34** | −$224.44 | −$191.10 | −19.1% | 0.96 | 40.3% | 14.6 h | ~9.7% |
| Pullback v2 | 27 | −$53.82 | −$20.86 | −$74.68 | −7.5% | 0.74 | 16.2% | 19.7 h | ~1.6% |
| Breakout E01 | 3,719 | **+$103.79** | −$973.20 | −$869.41 | −86.9% | 0.629 | 87.0% | 2.4 h | ~33.8% |
| Breakout E02 | 1,599 | +$43.31 | −$683.55 | −$640.24 | −64.0% | 0.552 | 64.1% | 2.2 h | ~13.1% |
| Breakout E05_S30 | 605 | +$84.82 | −$206.10 | −$121.28 | −12.1% | 0.833 | 12.7% | 9.6 h | ~37.0% |
| CSM M01 | 1,304 | −$15.36 | −$53.30 | −$68.67 | −6.9% | 0.911 | 12.6% | 38.4 h | ~92% |
| CSM M05 | 1,429 | **+$15.93** | −$62.69 | −$46.76 | −4.7% | 0.944 | 7.0% | 32.8 h | ~86% |
| CSM M06 | 1,418 | −$58.89 | −$134.51 | −$193.41 | −19.3% | 0.842 | 26.3% | 16.7 h | ~87% |

`Total cost` = slippage + spread + fees + funding, shown as a negative PnL
contribution. `Gross PnL` is before all four. For the pullback rows, the cost
is fees only; slippage, spread, and funding were not modelled.

Two rows deserve emphasis:

- **Breakout E01 has the largest positive raw gross in dollars among the
  full-period variants (+$103.79 over three years), and it still lost 87% of
  equity.** Its cost bill was 9.4× the gross edge.
- **CSM M05 is the only CSM variant with positive raw gross (+$15.93 over 21
  months), and it still lost 4.7%.** Its cost bill was 3.9× the gross edge.

---

## 3. The central metric: gross edge per unit of traded notional

Returns on equity are misleading when capital deployment differs by an order of
magnitude. The clean comparison is **gross edge per dollar of entry notional**
and **cost per dollar of entry notional**, both in basis points (1 bp = 0.01%).

| Study / config | Gross edge (bp/$ entry) | Cost (bp/$ entry) | Net (bp/$ entry) | Cost ÷ gross |
|---|---:|---:|---:|---:|
| Pullback v1 | +1.11 | 7.50 | −6.39 | 6.7× |
| Pullback v2 | −19.35 | 7.50 | −26.85 | n/a (gross < 0) |
| Breakout E01 | +1.71 | 16.03 | −14.32 | 9.4× |
| Breakout E02 | +1.01 | 16.00 | −14.99 | 15.8× |
| Breakout E03 | +1.61 | 16.00 | −14.39 | 10.0× |
| Breakout E04 | +1.70 | 16.00 | −14.30 | 9.4× |
| Breakout E05_S30 | **+6.64** | 16.14 | −9.50 | 2.4× |
| Breakout E05_S25 | **+6.86** | 16.00 | −9.14 | 2.3× |
| CSM M01 | −4.72 | 16.37 | −21.09 | n/a |
| CSM M02 | −1.02 | 16.39 | −17.41 | n/a |
| CSM M03 | −10.19 | 16.05 | −26.24 | n/a |
| CSM M04 | −10.02 | 16.06 | −26.08 | n/a |
| CSM M05 | **+4.07** | 16.03 | −11.96 | 3.9× |
| CSM M06 | −7.43 | 16.97 | −24.40 | n/a |

**How to read this table:** if you trade $100 of notional, the best breakout
grid made about $0.066 gross and paid $0.161 in costs. The best CSM variant made
about $0.041 gross and paid $0.160. Pullback v1 made about $0.011 gross and
paid $0.075 (on its own, understated cost model). In every case the cost hurdle
was larger than the edge — by 2.3× at best.

This is the single most important finding in the post-mortem. The strategies
were not "almost working" after a small parameter tweak. They were asking a
1–7 bp signal to pay an 8–16 bp toll.

### 3.1 What the gross edge actually was

| Study | Raw gross (R per trade) | Raw gross ($) | Interpretation |
|---|---:|---:|---|
| Breakout E01 | +0.022R | +$103.79 | statistically indistinguishable from zero |
| Breakout E02 | +0.016R | +$43.31 | zero |
| Breakout E05_S30 | +0.102R | +$84.82 | best dev grid, still below cost |
| CSM M05 | +0.005R | +$15.93 | zero |
| CSM M01 | −0.005R | −$15.36 | negative |
| Pullback v1 | +0.010R | +$33.34 | zero |
| Pullback v2 | −0.134R | −$53.82 | negative |

The breakout R figures are the study's own frictionless decomposition. The CSM
and pullback R figures are derived by dividing raw gross dollars by summed risk
cash from the trade logs. They are indicative, not exact, because risk cash
varies with equity. The conclusion does not depend on the exact value: every
estimate is within a few hundredths of an R of zero, while the cost drag is
0.02–0.50R.

---

## 4. Cost attribution

### 4.1 Exact decomposition

| Study / config | Slippage | Spread | Fees | Funding | Total cost | Fees share |
|---|---:|---:|---:|---:|---:|---:|
| Pullback v1 | not modelled | not modelled | $224.44 | not modelled | $224.44 | 100% |
| Pullback v2 | not modelled | not modelled | $20.86 | not modelled | $20.86 | 100% |
| Breakout E01 | $242.85 | $121.42 | $607.12 | −$1.81 | $973.20 | 62.4% |
| Breakout E02 | $170.84 | $85.42 | $427.10 | −$0.19 | $683.55 | 62.5% |
| Breakout E05_S30 | $51.08 | $25.54 | $127.70 | −$1.78 | $206.10 | 62.0% |
| CSM M01 | $19.54 | included | $32.57 | −$1.19 | $53.30 | 61.1% |
| CSM M05 | $23.46 | included | $39.09 | −$0.14 | $62.69 | 62.4% |
| CSM M06 | $47.54 | included | $79.24 | −$7.73 | $134.51 | 58.9% |

For CSM, the trade log does not split slippage from spread; the `slippage+spread`
line is the combined fill-price concession. The percentages still reconcile:
fees are ~60–63% of total cost, fill costs ~32–37%, funding 0.2–6%.

### 4.2 The cost model is arithmetically consistent

For breakout and CSM, the implied round-trip cost is exactly the configured
0.16% of entry notional:

- Breakout E01: $973.20 / $607,119 = 16.03 bp.
- Breakout E02: $683.55 / $427,090 = 16.00 bp.
- CSM M05: $62.69 / $39,097 = 16.03 bp.

For pullback, the implied round-trip cost is exactly the configured 0.075%:

- Pullback v1: $224.44 / $299,253 = 7.50 bp.
- Pullback v2: $20.86 / $27,813 = 7.50 bp.

So the engines applied their own assumptions correctly. The problem is that the
assumptions were **not the same across studies**, and the pullback assumption
was the most optimistic.

### 4.3 Funding

Funding was a minor cost in the market-neutral and short-horizon studies and a
material cost only in the long-only CSM variant:

| Study | Funding PnL | Why |
|---|---:|---|
| Breakout | −$0.14 to −$1.81 | intraday-to-2-day holds; few settlements |
| CSM M01–M05 | −$0.14 to −$1.41 | dollar-neutral book; long and short funding largely offset |
| CSM M06 | **−$7.73** | long-only; pays funding in positive-funding regimes |
| Pullback | not modelled | holds 15–20 h, so 2–3 settlements are possible |

The CSM M06 result is the cleanest evidence that funding is a real, directional
cost when the book is not neutral. It is also the reason Study A (funding/basis)
must model the sign explicitly: **positive funding means longs pay shorts**, so
a cash-and-carry position (long spot, short perp) *receives* funding when the
basis is positive. A directional long pays it.

---

## 5. Turnover, holding period, and capital efficiency

### 5.1 Activity

| Study / config | Trades | Avg hold | Annual turnover (× equity) | Time in market | Median notional / trade |
|---|---:|---:|---:|---:|---:|
| Pullback v1 | 220 | 14.6 h | ~158× (est.) | ~9.7% | ~$1,360 |
| Pullback v2 | 27 | 19.7 h | ~15× (est.) | ~1.6% | ~$1,030 |
| Breakout E01 | 3,719 | 2.4 h | ~405× | ~33.8% | ~$117 |
| Breakout E02 | 1,599 | 2.2 h | ~285× | ~13.1% | ~$247 |
| Breakout E05_S30 | 605 | 9.6 h | ~142× | ~37.0% | ~$211 |
| CSM M01 | 1,304 | 38.4 h | 36.5× (reported) | ~92% | ~$24 |
| CSM M05 | 1,429 | 32.8 h | 44.7× (reported) | ~86% | ~$25 |
| CSM M06 | 1,418 | 16.7 h | 95.6× (reported) | ~87% | ~$47 |

Turnover for breakout and pullback is estimated from summed entry notional × 2
divided by initial equity and years; CSM turnover is the reported figure from
the study's own metrics (turnover = entry + exit notional / average equity /
years). The estimates are for ordering, not for precise comparison.

### 5.2 Capital deployment

| Study / config | Avg deployed notional | Deployed ÷ equity | Net CAGR | Net return on deployed capital |
|---|---:|---:|---:|---:|
| Pullback v1 | ~$132 | ~13% | −5.4% | ~−38%/yr |
| Pullback v2 | ~$17 | ~2% | −2.0% | ~−120%/yr |
| Breakout E01 | ~$55 | ~6% | −49.2% | ~−525%/yr |
| Breakout E02 | ~$35 | ~4% | −28.9% | ~−610%/yr |
| Breakout E05_S30 | ~$78 | ~8% | −6.9% | ~−86%/yr |
| CSM M05 | ~$94 | ~9% | −3.0% | ~−32%/yr |
| CSM M01 | ~$100 | ~10% | −4.4% | ~−36%/yr |

`Avg deployed notional` is entry notional per trade (or per leg, for CSM) ×
number of concurrent positions × time in market. `Net return on deployed
capital` is net PnL ÷ average deployed notional ÷ years. These are indicative
because the notional path varies within each trade; the ordering is robust.
Because the denominator is time-weighted, event-driven strategies with low time
in market show very large negative returns on deployed capital. Using notional
per trade while in a trade instead of the time-weighted figure is less extreme
(E02: about −80%/yr rather than −610%/yr) but does not change the conclusion.

**The sizing paradox.** The CSM study is the clearest example. It risked 0.25%
per leg with a 3-ATR stop, and the 4H stop distance was ~12% of price. Each leg
was therefore only ~2% of equity, the four-leg book was ~8–11% of equity, and
the 1.0% portfolio risk cap was reached before the 1.0× gross leverage target.
The strategy was structurally unable to deploy capital. Raising risk to deploy
more would have raised drawdown proportionally, and tightening stops to deploy
more would have raised cost drag in R. Neither is a free fix.

**The breakout study is the opposite.** Tight 1.5-ATR stops meant each trade
deployed 12–25% of starting equity, and 3,719 trades meant ~405× annual
turnover. It deployed far more capital per unit of time than CSM, but paid for
it with a 16 bp toll on every round trip. Its return on deployed capital was
catastrophic.

**Pullback sat in between but was mostly idle.** It deployed ~1.0–1.4× equity
per trade, yet was in the market only ~2–10% of the time. Its wide stops kept
cost drag per trade low (~0.07R), but its gross edge was also approximately
zero. The low cost drag is a property of the wide stop, not of low activity:
annual turnover was still ~158×.

### 5.3 What "capital efficiency" should mean in Project 04

Report all four, not just return on equity:

1. **Return on equity** — what the account experiences.
2. **Return on average deployed notional** — whether the signal is any good per
   dollar at risk.
3. **Capital utilisation** — average deployed notional ÷ equity, and time in
   market.
4. **Cost per unit of deployed notional per year** — the drag the strategy pays
   for being active.

A strategy that earns 2%/yr on 10% utilisation is not the same as one that earns
2%/yr on 100% utilisation, even though the equity return is identical.

---

## 6. Where each strategy actually died

### 6.1 Volatility breakout: cost geometry, on top of a zero edge

The breakout had a tiny positive frictionless edge (+0.016 to +0.041R) and a
very large cost drag (0.45–0.50R). The sequence was:

1. Raw edge: +0.02 to +0.04R. A 2R/1R structure needs a 33.3% win rate; realised
   was 30.8–31.6%. The signal did not clear its own breakeven.
2. Slippage + spread: −0.15 to −0.17R. A coin flip became a loser.
3. Fees + funding: another −0.28 to −0.33R. Net −0.42 to −0.48R.

The E05 grid confirmed the geometry: widening the stop from 1.5 to 3.0 ATR cut
cost drag from 0.455R to 0.219R and raised development PF from 0.577 to 0.833.
But the best variant still lost money, and on its single validation pass the
raw edge turned negative (−0.042R). This is important: **the grid improved the
cost geometry without creating an edge.** It is the cleanest demonstration that
cost tuning cannot rescue a signal with no gross edge.

### 6.2 Cross-sectional momentum: no reliable gross edge, and a tiny book

Five of six variants had negative raw gross. The exception, M05, made +$15.93
on ~$1,000 over 21 months — about +4.1 bp per dollar traded. It paid 16 bp.
The book was dollar-neutral, so funding was almost irrelevant (−$0.14); fees
and fill costs were the whole story. Longs and shorts were both negative in
M01–M04, and the long-only M06 also lost, so the short leg was not the sole
problem. Faster rebalancing (M03,
12h) roughly doubled turnover and more than tripled the loss. The regime filter
(M04) did not help.

The structural issue was the sizing: 0.25% risk × 3-ATR stop × ~12% stop
distance = ~2% notional per leg. The strategy could not get enough capital into
the book for the edge, even if the edge had been real, without changing the
risk model. That is a new hypothesis, not a parameter tweak.

### 6.3 Pullback: low cost drag, no edge

Pullback v1 had the lowest cost drag of the three (~0.07R per trade) because it
held for ~15 hours and used wide 2.3-ATR stops. Its raw gross was +$33.34 over
3.78 years — about +1.1 bp per dollar traded, or +0.9%/yr on equity. Fees of
$224.44 turned that into −$191.10. So even the "cheap" strategy had a gross
edge of approximately zero.

Pullback v2 is a separate warning. The "stricter" filters cut the sample to 27
trades over 3.78 years. Its raw gross was −$53.82, so the loss was not a cost
problem at all; it was a tiny, negative, in-sample sample. Twenty-seven trades
cannot support any inference, and the v2 filters look like in-sample fitting.

---

## 7. Regime and out-of-sample stability

| Study | OOS evidence | Result |
|---|---|---|
| Breakout E01–E04 | 60/20/20 split + 8 rolling walk-forward folds | 0 of 8 folds positive for all four experiments; PF degrades from dev to test |
| Breakout E05_S30 | one pre-registered validation pass | PF 0.833 dev → 0.684 val; raw R +0.102 → −0.042 |
| CSM M01–M06 | none; stopped at development gate | validation and test not run; test sealed |
| Pullback v1/v2 | none; single in-sample run | no dev/val/test split; v2 is 27 trades |

The breakout result is the strongest evidence because it survived a proper
walk-forward. The CSM result is a development-only rejection, which is valid
under its pre-registration but weaker as a general statement about
cross-sectional momentum. The pullback result is the weakest: no OOS split, no
pre-registration, and v2 is too small to interpret.

**Regime observations:**

- Breakout performs worst in quiet, compressed regimes because the fixed
  percentage cost is largest relative to the small ATR. Compression selects the
  periods where costs are most punitive.
- CSM's regime filter (M04) did not help; the drawdown filter reduced turnover
  slightly but did not improve per-trade economics.
- Pullback's London/US session filter reduced trade count but did not create a
  positive edge. v2's additional filters made the sample too small to evaluate.

None of the three has a regime in which it is reliably profitable. That is the
relevant fact for Project 04: the new studies should report performance by
volatility, spread, liquidity, and funding regime, but should not assume a
regime filter will rescue a zero-edge signal.

---

## 8. Independent execution-economics audit

This section audits the assumptions and implementation, independent of the
strategy results. It answers: *if the signal had been real, would the backtest
have measured the executable PnL correctly?*

### 8.1 Fee schedule consistency — **material inconsistency**

| Study | Entry fee/side | Exit fee/side | Slippage/side | Spread/side | Round trip |
|---|---:|---:|---:|---:|---:|
| Breakout | 0.050% | 0.050% | 0.020% | 1 bp | 0.160% |
| CSM | 0.050% | 0.050% | 0.020% | 1 bp | 0.160% |
| Pullback v1/v2 | 0.0375% | 0.0375% | 0 | 0 | 0.075% |

The pullback fee is 25% lower per side than the other two, and it omits
slippage and spread entirely. No comment in the code justifies the lower tier.
Entries are at market/stop, so the taker assumption is the relevant one.

**Harmonised-cost impact (before funding):**

| Study | Original net | Cost at 0.16% round trip | Harmonised net |
|---|---:|---:|---:|
| Pullback v1 | −$191.10 | $478.80 | **−$445.46** |
| Pullback v2 | −$74.68 | $44.50 | **−$98.32** |

The pullback conclusion (rejected) does not change, but the magnitude was
understated by roughly 2.3×. Any future comparison must use one cost model.

### 8.2 Slippage and spread — **fixed, not book-based**

All three studies use a fixed adverse assumption (0.02%/side + 1 bp/side for
breakout and CSM; zero for pullback). None reconstructs the historical book,
models depth, or varies cost with volatility or spread regime. This is
acceptable for a first-pass rejection, but it is not sufficient for a strategy
whose edge is a few basis points. In stress, spreads widen and slippage rises;
a fixed 3 bp/side assumption will overstate the edge exactly when it matters.

### 8.3 Funding — **correct sign in two studies, absent in one**

- Breakout and CSM use actual historical funding and apply it at settlement.
- The sign convention is correct: positive funding is a cost to longs and a
  credit to shorts. CSM M06 (long-only) pays $7.73, while the dollar-neutral
  variants pay ~$0.14–$1.41. That is the expected pattern.
- Pullback does not model funding at all, despite holding for 15–20 hours
  (2–3 settlements). The sign of the omitted cost depends on the side and the
  funding regime; it is not automatically negative, but it is not zero.

### 8.4 Contract multipliers and notional — **no bug in the closed studies, but a gap for Project 04**

All three studies traded linear USDT-M perpetuals with quantity denominated in
the base asset. No inverse contracts, no 1000x meme contracts, and no spot leg
were used. The notional arithmetic is therefore simple (`qty × price`), and the
trade logs reconcile to the cost model. The four unavailable plain tickers
(SHIB, PEPE, BONK, FLOKI) were correctly skipped rather than silently mapped to
`1000x` contracts.

Project 04 cannot inherit this simplicity. Study A needs a spot leg and a
perpetual leg; Study B may trade contracts with non-unit multipliers. The new
engine must carry an explicit `contract_multiplier`, `qty_unit`, and
`settlement_asset` per instrument, and must reject any instrument whose
multiplier is unknown.

### 8.5 Risk-cap and sizing implementation — **the CSM cap binds by construction**

| Study | Risk per trade | Stop distance | Notional per trade | Portfolio cap | Effective deployment |
|---|---:|---:|---:|---:|---:|
| Breakout | 0.25% | 0.41–0.46% | ~12–25% equity | max 5× notional/margin | ~4–8% time-weighted |
| CSM | 0.25% per leg | ~12% (3 ATR, 4H) | ~2–3% equity per leg | 1.0% portfolio risk | ~9–10% gross |
| Pullback | 1.5% | ~1.0–2.5% (2.3 ATR, 1H) | ~1.0–1.4× equity | none | ~2–13% time-weighted |

The CSM cap is not a bug, but it is a structural constraint that makes the
results hard to compare with a fully invested book. With four legs at 0.25%
risk each, the 1.0% portfolio cap is exactly reached; the 1.0× gross leverage
target is never reached because the stop distance is so wide. The study
correctly documented this, but it means the equity return understates the
per-unit-of-notional cost drag. The diagnostics therefore report both.

The breakout's `max_notional_leverage: 5.0` is a margin cap, not an equity
leverage target. Median notional/margin is 5.0×, but margin is only ~5–10% of
equity, so effective notional/equity is ~12–25% per trade. This is internally
consistent, but it should be labelled clearly in any future report.

### 8.6 Fill timing, latency, and gaps — **pullback has a look-ahead risk**

| Study | Signal timing | Entry fill | Exit fill | Latency modelled |
|---|---|---|---|---|
| Breakout | bar close | next bar open | stop-market / target | none |
| CSM | rebalance anchor | next 1H open | next 1H open | none |
| Pullback | bar close | **same bar close** | stop / partial / trail price | none |

The pullback entry is the outlier. It computes the signal from the completed
bar and fills at that same bar's close. In practice you cannot know the close
until the bar has closed, so the executable fill is the next bar's open (or
later). This is a zero-latency, potentially look-ahead assumption. It is small
per trade but systematic across 220 trades. Combined with the missing slippage,
it makes the pullback result the least trustworthy of the three.

The breakout has a gap filter (`gap > 0.30 ATR` skips entry), which is good, but
stop exits are filled at the stop price without gap-through slippage. CSM fills
at the next 1H open, which is realistic for a rebalance but still ignores
latency and queue.

### 8.7 Cost reconciliation — **passes**

The trade logs reconcile exactly:

- `net = gross − fees + funding`, where funding is signed PnL.
- `gross = raw_gross − slippage − spread`.
- Implied cost per entry notional equals the configured rate to within 0.2 bp.
- CSM's reported cost decomposition matches the sum of the trade log to the
  cent (e.g. M05: $23.46 + $39.09 + $0.14 = $62.69).

This is a genuine strength of the two pre-registered studies. The accounting is
not the problem; the assumptions are.

### 8.8 Audit verdict

| Finding | Severity | Affected study | Action for Project 04 |
|---|---|---|---|
| Pullback fee 0.0375%/side vs 0.05% | High | Pullback | one shared cost model |
| Pullback no slippage/spread | High | Pullback | book-based or stressed cost |
| Pullback same-bar close entry | High | Pullback | next-bar/latency fill |
| Pullback no funding | Medium | Pullback | model settlements |
| Fixed slippage/spread across regimes | Medium | All | stress by spread/vol regime |
| Stop fills at exact stop price | Medium | Breakout | gap-through slippage |
| CSM risk cap binds, low deployment | Medium | CSM | separate capital model |
| No latency/queue/partial fills | Medium | All | 50/100/250 ms scenarios |
| No contract multiplier abstraction | Low (closed) / High (new) | All | explicit multiplier field |
| Funding sign convention | Pass | Breakout/CSM | keep and test |

---

## 9. Statistical validity

The three studies are not equally informative.

| Study | Trades | Independence | OOS | Effective evidence |
|---|---:|---|---|---|
| Breakout | 1,425–3,719 | sequential single instrument; mostly non-overlapping | 8 walk-forward folds | **strong** |
| CSM | 1,304–2,703 | 4-leg books; overlapping holds; cross-sectionally correlated | none (dev only) | **moderate** |
| Pullback v1 | 220 | sequential single instrument; non-overlapping | none | **weak** |
| Pullback v2 | 27 | sequential; non-overlapping | none | **very weak** |

Three statistical cautions for the new programme:

1. **Do not treat every trade as independent.** CSM's 1,304 trades are 4-leg
   books rebalanced every 12–24 hours; the effective number of independent
   observations is far smaller. Confidence intervals must use time-blocked
   bootstrap or event clustering, not i.i.d. trade resampling.
2. **Overlapping labels leak.** Any ML or signal study with a forward horizon
   must purge overlapping observations and embargo the boundary between train
   and test. This was not an issue for the closed rule-based studies, but it
   will be for Project 04.
3. **Multiple testing inflates the best result.** The breakout grid ran six
   variants and selected the best on development; its validation pass then
   failed. That is the correct outcome, but it is also a reminder that the best
   of N variants is biased upward. Project 04 should pre-register the number of
   variants and report the selection-adjusted result.

---

## 10. What the three failures jointly imply

1. **Price-direction rules on OHLCV did not produce a gross edge.** Breakout,
   pullback, and cross-sectional momentum are three different ways of betting on
   price continuation/reversion. All three had gross edges within a few bp of
   zero. The common failure is the signal, not the implementation.
2. **Costs determine the speed of failure, not the existence of failure.**
   Breakout's high turnover made a zero edge fail in months. Pullback's wide
   stops kept cost drag per trade low, so the same zero edge failed more slowly.
   CSM's tiny book made the equity loss look small while the per-notional loss
   was large.
3. **The cost hurdle is the design constraint.** At a 0.16% round-trip cost, a
   strategy needs a gross edge above **16 bp per dollar of entry notional**
   (8 bp per dollar of round-trip notional) just to break even on a trade. At
   50–400× annual round-trip turnover, that same cost becomes **4–32% of equity
   per year**. That is a high bar for a 1H/4H price-pattern signal. It is a
   plausible bar for a funding/basis or order-flow signal, but it must be
   measured, not assumed.
4. **Sizing cannot create edge.** The CSM book was too small to matter; the
   breakout book was large enough to lose quickly. Neither sizing choice
   changed the sign of the gross edge. Leverage changes variance, not
   expectancy.
5. **The next study must be judged on executable edge, not informational
   edge.** A signal that predicts the next 1–5 bp move is interesting but not
   tradeable at 8–16 bp round-trip cost. Project 04 must report gross edge,
   each cost component, and net edge in the same units, and must reject a study
   whose gross edge does not clear the hurdle before execution stress.

---

## 11. Requirements for Project 04 implied by this audit

These are constraints on the new programme, not strategy ideas.

1. **One shared execution model.** Funding, basis, and order-flow studies must
   use the same fee/slippage/spread/latency assumptions, with a single source of
   truth in `execution.yaml`. No study-specific optimistic defaults.
2. **Cost hurdle first.** Before running a strategy, compute two hurdles:
   the per-dollar hurdle (16 bp per dollar of entry notional, or 8 bp per
   dollar of round-trip notional) and the annual equity hurdle
   (`cost_per_round_trip_bp × expected_annual_turnover`, e.g.
   8 bp × 50 = 400 bp = 4%/yr). If the hypothesised gross edge is below either
   hurdle, do not run the backtest.
3. **Measure the edge in bp per dollar traded, not just % return.** Report
   gross bp, cost bp, net bp, and the cost/gross ratio for every experiment.
4. **Separate informational from executable edge.** For Study B, report the
   predictive edge at 10s/1m/5m horizons before and after latency (50/100/250
   ms) and queue assumptions. A signal that only works at zero latency is not
   executable.
5. **Model the capital actually deployed.** For Study A, report spot inventory,
   futures margin, total capital tied up, utilisation, and return on total
   deployed capital. Do not report return on a notional that is never funded.
6. **Respect the funding sign.** Positive funding is a credit to the short
   perpetual and a cost to the long. Cash-and-carry (long spot, short perp)
   receives funding when the basis is positive; a directional long pays it.
7. **Do not inherit directional risk settings.** Study A needs its own
   margin/capital model, including both legs' fees, spot inventory, and the
   possibility that the basis widens before it converges.
8. **Cluster the statistics.** Use event clustering, time-blocked bootstrap,
   purging/embargo, and report the effective sample size. Do not treat 1,000
   overlapping trades as 1,000 independent observations.
9. **No rescuing.** Once a study fails its pre-registered gate, close it,
   document it, and tag it. A new hypothesis requires a new pre-registration.
10. **Preserve the closed studies.** The breakout and CSM manifests, tags, and
    sealed test sets remain untouched. This document reads only their
    development results and trade logs.

---

## 12. Reproduction

The aggregates above were produced from the per-trade logs with:

```python
import pandas as pd

# Breakout
df = pd.read_csv("volatility_breakout/experiments/results/E01/trades.csv")
raw   = df.raw_gross_pnl.sum()
gross = df.gross_pnl.sum()
fees  = df.entry_fee.sum() + df.exit_fee.sum()
fund  = df.funding_total.sum()
slip  = df.slippage_cost.sum()
spread= df.spread_cost.sum()
net   = df.net_pnl.sum()
notional = df.notional.sum()

# CSM
df = pd.read_csv("cross_sectional_momentum/experiments/results_development/M05/trades.csv")
raw   = df.raw_gross_pnl.sum()
gross = df.gross_pnl.sum()
fees  = df.fees.sum()
fund  = df.funding.sum()
net   = df.net_pnl.sum()
turnover = df.turnover.sum()
```

Pullback fee attribution was obtained by instrumenting the fee lines in
`pullback_swing_1h.py` and `pullback_swing_1h_v2.py` with a running accumulator
and re-running the same data. The unmodified scripts reproduce the reported
equity curves; the instrumented copies differ only by the accumulator.

Key source files:

- `volatility_breakout/experiments/results/{E01..E04}/trades.csv`
- `volatility_breakout/experiments/results_development/{E05_S20,E05_S25,E05_S30,E06_DONCH,E06_TRAIL}/trades.csv`
- `cross_sectional_momentum/experiments/results_development/{M01..M06}/trades.csv`
- `maxima/lab/pullback_swing_1h.py`, `pullback_swing_1h_v2.py`
- `maxima/lab/equity_curve_1h_swing.csv`, `equity_curve_1h_swing_v2.csv`

---

## Appendix A — per-experiment summary

### A.1 Breakout, full period (3 years)

| Exp | Trades | Raw gross | Gross | Fees | Slippage+spread | Funding | Net | Net R | PF |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| E01 | 3,719 | +$103.79 | −$260.48 | $607.12 | $364.27 | −$1.81 | −$869.41 | −0.424 | 0.629 |
| E02 | 1,599 | +$43.31 | −$212.95 | $427.10 | $256.26 | −$0.19 | −$640.24 | −0.481 | 0.552 |
| E03 | 1,499 | +$67.45 | −$184.44 | $419.82 | $251.89 | −$0.42 | −$604.68 | −0.470 | 0.564 |
| E04 | 1,425 | +$69.21 | −$175.07 | $407.14 | $244.28 | −$0.14 | −$582.34 | −0.458 | 0.567 |

### A.2 Breakout, development grid (1.8 years)

| Exp | Trades | Raw gross | Gross | Fees | Slippage+spread | Funding | Net | Net R | PF |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| E05_S20 | 829 | +$55.29 | −$81.21 | $227.51 | $136.51 | −$0.41 | −$309.14 | −0.284 | 0.678 |
| E05_S25 | 701 | +$120.52 | +$15.08 | $175.74 | $105.45 | −$0.27 | −$160.94 | −0.162 | 0.812 |
| E05_S30 | 605 | +$84.82 | +$8.20 | $127.70 | $76.62 | −$1.78 | −$121.28 | −0.117 | 0.833 |
| E06_DONCH | 793 | +$11.26 | −$147.73 | $264.98 | $158.99 | −$2.00 | −$414.70 | −0.458 | 0.601 |
| E06_TRAIL | 855 | +$18.36 | −$148.53 | $278.14 | $166.89 | −$0.29 | −$426.97 | −0.458 | 0.528 |

### A.3 Cross-sectional momentum, development (1.55 years)

| Exp | Trades | Raw gross | Gross | Fees | Slippage+spread | Funding | Net | Net R | PF |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| M01 | 1,304 | −$15.36 | −$34.91 | $32.57 | $19.54 | −$1.19 | −$68.67 | −0.031 | 0.911 |
| M02 | 1,471 | −$3.71 | −$25.48 | $36.29 | $21.77 | −$1.41 | −$63.18 | −0.028 | 0.921 |
| M03 | 2,703 | −$72.49 | −$115.18 | $71.16 | $42.69 | −$0.36 | −$186.70 | −0.035 | 0.836 |
| M04 | 2,701 | −$67.13 | −$107.33 | $67.01 | $40.21 | −$0.43 | −$174.77 | −0.035 | 0.834 |
| M05 | 1,429 | +$15.93 | −$7.53 | $39.09 | $23.46 | −$0.14 | −$46.76 | −0.016 | 0.944 |
| M06 | 1,418 | −$58.89 | −$106.44 | $79.24 | $47.54 | −$7.73 | −$193.41 | −0.029 | 0.842 |

### A.4 Pullback, in-sample (3.78 years)

| Config | Trades | Gross before fees | Fees | Net | PF | Max DD | Avg hold |
|---|---:|---:|---:|---:|---:|---:|---:|
| v1 | 220 | +$33.34 | −$224.44 | −$191.10 | 0.96 | 40.3% | 14.6 h |
| v2 | 27 | −$53.82 | −$20.86 | −$74.68 | 0.74 | 16.2% | 19.7 h |

Pullback gross is before fees only; slippage, spread, and funding were not
modelled, so the true net is worse than shown.
