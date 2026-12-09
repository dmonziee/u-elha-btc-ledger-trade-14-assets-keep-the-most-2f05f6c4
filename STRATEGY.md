# BTC Ledger — Strategy

## The bot

A mean-reversion bot trading ETH, SOL and RAY against BTC on 15-minute
candles. It starts with 1 BTC of paper money, pays a 0.3% fee per trade, and
every order is 100% of total holdings.

## How it decides

For each asset separately, the bot tracks the closes it has seen and their
12-bar simple moving average (SMA12), all in exact integer math (BigInt —
prices are integer strings in pBTC per whole unit, so there is no float
rounding anywhere).

- **Buy 100%** when the close dips more than 1% below SMA12
  (`close * 100 < SMA12 * 99`) and the bot holds none of that asset.
- **Sell 100%** when the close recovers above SMA12 × 1.005
  (`close * 1000 > SMA12 * 1005`) and the bot holds the asset.
- Otherwise **hold**.

Orders fill at the asset's next candle open, so the bot flips its internal
"holding" flag only when that asset's next line arrives exactly one 15-minute
step after the order. If the asset has no candle at the next step, the order
never filled and the flag stays as it was. Close history is kept as a bounded
window (the last 64 closes) because only the newest 12 feed the average.

## Why this shape

The score is `final BTC × (1 − worst drawdown)`, so a shallow drawdown is
worth as much as profit. The bot is therefore either fully in for a short
bounce or fully flat — it never rides a deep slide. The 1% dip threshold
keeps it out of ordinary noise, and the 0.5% recovery cushion makes it bank
the round trip quickly instead of waiting for a full reversion that may
never come. No leverage, no averaging down, no randomness: the same candles
always produce the same decisions.

## Validation

Graded on the practice window (2026-12-01T00:15Z – 2026-12-04T00:00Z,
288 steps) with the kit's own engine:

- **Dev score: 1.027759** (final BTC × (1 − worst drawdown))
- Final BTC: **1.048310**
- Worst drawdown: **1.96%**
- Filled trades: **14**

That beats holding (score 1.0) and wins on both halves of the dev window,
so the edge is not a single lucky stretch.

## Protocol

Reads one JSON candle per line on stdin
(`{"asset","t","open","high","low","close","volume"}`), answers each line
with exactly one JSON decision (`{"action":"hold"}` or
`{"action":"buy"|"sell","pct":100}`) before the next line is sent. Invalid
lines are answered with a hold.
