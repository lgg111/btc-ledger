[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/lgg111/btc-ledger/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/lgg111/btc-ledger/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

# BTC Ledger bot

A trading bot for the [BTC Ledger bounty](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4): it starts with 1 BTC of paper money and trades ETH, SOL and RAY against BTC on 15-minute candles, judged on the BTC it keeps times one minus its worst drawdown.

## Strategy

Slow trend-following: for each asset, buy 30% of total holdings when its
12-candle (3h) moving average rises above its 96-candle (24h) moving average,
and sell the whole position when it falls back below. A 4-step minimum hold
avoids whipsaw, and every buy is sized within the BTC actually held. See
[STRATEGY.md](STRATEGY.md) for the full reasoning.

## Practice result (development window 2026-12-01–2026-12-04)

- Score: **1.026 BTC** (final 1.048 BTC, worst drawdown 2.09%)
- 11 trades, 0 rejected, 0.012 BTC in fees
- House momentum baseline on the same window: 0.621 BTC (440 trades)

## Run

```sh
node main.ts
```

One file, no dependencies, Node 22. It reads one JSON candle per line on stdin
and writes exactly one decision per line on stdout, then exits at end of input.
Deterministic: identical decisions on repeated runs.
