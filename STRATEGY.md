# Strategy: patient EMA trend following with strict drawdown control

## Why this wins (and what it refuses to do)

The score is `final BTC x (1 - worst drawdown)`, floored once from exact
integers. A gain that comes with a deep drawdown is worth little: +10% with a
10% drawdown scores about 0.99. Two consequences drive every choice below:

1. **Drawdown control matters as much as return.** The bot would rather sit
   in BTC and score ~1.0 than churn through a choppy market and bleed fees.
2. **Fees punish activity.** Every round trip costs 0.6% (0.3% per fill). The
   momentum baseline buys and sells on every candle's direction: 440 trades
   and 0.232 BTC of fees on the practice window, for a score of 0.6209 BTC
   with a 21.2% drawdown. This bot makes 3 trades on the same window.

## Decisions

One decision per candle line, per asset (ETH, SOL, RAY, each quoted in BTC).
The bot reads 15-minute candles, answers each line before the next arrives,
and exits when stdin closes. No randomness, no clock, no network — the two
grading runs give byte-identical decisions.

| Situation | Decision |
|---|---|
| No position, trend confirmed (below) | `buy`, `pct: 30` |
| Position open, trend broken (below) | `sell`, `pct: 100` |
| Anything else | `hold` |

### Entry: a confirmed uptrend, all three at once

- **Trend filter:** fast EMA over 12 candles (3h) above slow EMA over 36
  candles (9h), and the close above the fast EMA.
- **Confirmation:** the close is up more than 2.5% over the last 8 candles
  (2h). A 2.5% move in 2 hours is a real move, not pool noise — a single
  candle's standard deviation is only ~0.3-0.5% per asset.
- **Size:** 30% of total holdings. Three legs of 30% is 90% maximum exposure,
  leaving a 10% BTC buffer so a buy is never rejected for insufficient BTC.
- **Patience rules:** no new buy in the last 12 steps (3h) of the window — a
  late buy would fill near the end and be force-sold at the close with
  another fee — and not within 12 steps after selling the same asset, which
  stops whipsaw re-entry after a stop-out.

### Exits: sell the whole position when any fires

- fast EMA crosses below slow EMA (trend reversal);
- the close falls 6% below its peak since entry (trailing stop);
- the close falls 3% below the entry price (hard stop);
- **equity guard:** total holdings fall 3% below their peak — every open
  position is exited on its next line, so a correlated drop in all three
  assets cannot dig a deep drawdown.

## Ledger tracking

The bot keeps its own exact integer ledger — BTC balance, quantities, latest
closes — mirroring the replay: a pending buy's BTC still counts in total
holdings until it fills at the next candle's open, and a fill is recognised
when the asset's next line arrives at `t + 15 minutes`. A buy is only sent
when the ledger says the BTC balance covers it, so orders are never rejected
for insufficient BTC. Money arithmetic is exact integers throughout; EMAs and
ratios use plain floats, which are deterministic for identical inputs.

## What the bot does not do

- It never trades on a single candle's direction, on high/low, or on volume
  (volume is always "0" in this feed).
- It never averages down, never pyramids, never uses leverage.
- It never overfits the practice window: the entry rule needs a genuine 2.5%
  move over 2 hours. In a flat or falling final window it simply stays in BTC.

## Practice results (kit grader, 1-4 Dec 2026, 288 steps)

- **This bot:** score **1.041238 BTC**, final **1.060137 BTC**, worst
  drawdown **1.78%** (17,827 ppm), **3 filled trades** (all buys, held to the
  end), 0 rejected orders.
- Momentum baseline: 0.6209 BTC, 21.2% drawdown, 440 trades.
- Hold baseline: exactly 1.0 BTC, no trades, no prize.
- Split-window robustness: first half (flat market, assets -0.9% to +0.4%)
  scores 1.0000 with **no trades** — correctly sat out; second half (strong
  uptrend, assets +8% to +9%) scores 1.0412 with 3 trades. The strategy does
  not depend on one half of the window.

The final window (11-14 Dec) is recorded after entries close, so no lookahead
is possible and nothing here is fitted to it.
