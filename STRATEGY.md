# Strategy: slow trend-following on ETH, SOL and RAY against BTC

## The goal

Start with 1 BTC of paper money and finish the 72-hour final window with the
most BTC, while keeping the worst drawdown shallow. The score is
final BTC × (1 − worst drawdown), so a strategy that gains a little and never
gives much back beats one that gains a lot and crashes.

## The rule

For each asset (ETH, SOL, RAY, each quoted in BTC), keep two moving averages
of its close price:

- **Fast average:** the mean of the last 12 closes (12 × 15 min = 3 hours).
- **Slow average:** the mean of the last 96 closes (96 × 15 min = 24 hours).

- **Buy** when the fast average rises above the slow average (the asset is in
  an uptrend against BTC) and the bot holds none of that asset. It buys 30%
  of total holdings.
- **Sell** the whole position when the fast average falls back below the slow
  average (the uptrend is over).
- **Otherwise hold.** No other signal is used: no volume (the feed reports
  volume 0), no high/low, no clock, no randomness.

Two guardrails sit on top of the rule:

- **Minimum hold of 4 steps (1 hour) after a buy.** A crossover that flips
  back within the hour is usually noise; waiting it out avoids whipsaw trades
  that only pay the 0.3% fee.
- **Sizing within the BTC actually held.** The bot tracks its own ledger (BTC
  balance and position quantities, inferred from its fills) and caps each buy
  at 90% of the BTC it can actually spend, so an order is never rejected for
  insufficient funds.

A third guard sits above both, a **drawdown guard** against a sharp adverse
move on the unseen final window. The bot tracks total holdings against their
peak (in pBTC, exact integers). When holdings fall more than 3% below the
peak, the guard latches on: it sells half of every open position (the pct sent
is half the position's value as a share of total holdings, at least 20, the
protocol minimum) and places no new buys. If the fall deepens past 5% while
the guard is latched, it exits the rest of each open position entirely. The
guard unlatches once holdings recover to within 2% of the peak, and the 3%/2%
hysteresis keeps it from flickering on a wobble around the line. The guard is
a risk control, not a trend signal, so its cuts fire even inside the post-buy
cooldown. On the practice window the worst drawdown is 2.09%, so the guard
never trips there and the practice score is unchanged; it is there purely to
cap the drawdown on a final window that turns against the bot.

## Why this shape

- **Few trades.** A 3-hour fast average against a 24-hour slow average only
  crosses a handful of times in 288 steps. On the practice window the bot
  trades 11 times and pays 0.012 BTC in fees. The house momentum baseline
  trades on every candle's direction (440 trades) and pays 0.23 BTC in fees —
  that fee alone is why it finishes at 0.79 BTC.
- **Small size.** Each entry risks 30% of total holdings, so even if all three
  assets signal at once, at most ~90% is in the market and a single bad asset
  cannot sink the ledger. Lower size also keeps the drawdown shallow, which
  the score rewards directly.
- **Quick exit.** The crossover is the exit as well as the entry, so a
  position never rides a falling asset for long. On the practice window the
  worst drawdown is 2.09%.

## Robustness (the final window is unseen)

Nothing here is tuned to the final window, which is recorded after entries
close. The parameters sit on a broad plateau, not a knife edge: on the
practice window, fast averages of 8–16, slow averages of 64–96 and sizes of
25–35% all score within ~1% of each other, and the rule behaves the same way
in both halves of the practice window (flat-to-down first half: score 0.985,
loses ~1.5%; strong up-move second half: score 1.027, gains ~4.5%). In a
downtrend the averages stay crossed down, the bot stays in BTC, and the ledger
sits near 1.0 with almost no drawdown — it only pays when a real uptrend
appears.

## Determinism

All arithmetic is exact integer arithmetic (BigInt) on the price strings; the
bot reads no clock, seeds no randomness, and takes no wall-clock limit. Two
runs on the same candles give identical decisions on every line (verified:
the local grader's L1 regrade reproduces byte for byte).

## Practice result (development window, 2026-12-01–2026-12-04)

- Score: 1,025,717,681,763 pBTC (1.026 BTC)
- Final BTC: 1,047,649,221,809 pBTC (1.048 BTC)
- Worst drawdown: 2.09%
- Trades: 11 (ETH 3, SOL 5, RAY 3), 0 rejected
- Fees paid: 0.012 BTC
- Drawdown guard: never trips on this window (worst drawdown 2.09% is below
  the 3% trip), so the score above is identical with and without it. The
  guard was verified separately on synthetic candles: a sharp crash trips it
  (half-cut, then a full exit of the remainder when the fall passes 5%),
  with no rejected decisions.

For comparison, the house momentum baseline on the same window scores
0.621 BTC (final 0.788 BTC, drawdown 21.2%, 440 trades), and the hold
baseline keeps exactly 1.0 BTC with no trades (which ranks below every entry
that traded).
