# btc-ledger-20261204

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/kikiady09-commits/btc-ledger-20261204/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/kikiady09-commits/btc-ledger-20261204/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

Patient EMA trend-following bot for the BTC Ledger bounty: it buys 30% of total holdings in ETH, SOL or RAY (each quoted in BTC) only on a confirmed uptrend — fast EMA above slow EMA plus a >2.5% move over 2 hours — holds while the trend lasts, and exits in full on trend reversal, a trailing stop, or a 3% equity-drawdown guard, so it keeps the most BTC while giving back the least.

## Run it

```sh
python3 main.py
```

Python 3.13, standard library only, no network, fully deterministic. The bot
reads one 15-minute candle per line on stdin:

```json
{"asset":"ETH","t":1767225600000,"open":"...","high":"...","low":"...","close":"...","volume":"0"}
```

and answers each line with exactly one decision line before the next arrives:

```json
{"action":"hold"}
{"action":"buy","pct":30}
{"action":"sell","pct":100}
```

It exits promptly when stdin closes. See [STRATEGY.md](STRATEGY.md) for the
full decision rules.

## Files

- `main.py` — the bot (entrypoint).
- `STRATEGY.md` — how the bot decides.
- `LICENSE` — MIT.
- `.makefun/owner.json` — claim file naming the payout wallet.

## Practice result (kit grader, 1–4 Dec 2026)

Score **1.041238 BTC** · final 1.060137 BTC · worst drawdown 1.78% · 3 filled trades · 0 rejected orders. Momentum baseline on the same window: 0.6209 BTC (440 trades, 21.2% drawdown). Hold: exactly 1.0, no trades.

---

<sub>Entered on [make.fun](https://make.fun/?ref=wk27fxyg&utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
