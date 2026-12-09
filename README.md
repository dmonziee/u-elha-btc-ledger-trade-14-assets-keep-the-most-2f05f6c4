# BTC Ledger — Mean-Reversion Bot

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/dmonziee/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/dmonziee/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A mean-reversion trading bot for the [make.fun](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
**BTC Ledger** bounty. It trades ETH, SOL and RAY against BTC on 15-minute
candles, starting from 1 BTC of paper money.

## Strategy

See [STRATEGY.md](STRATEGY.md). In short: per asset, buy 100% when the
BTC-quoted close dips more than 1% below its 12-bar simple moving average,
sell 100% when it recovers above the average plus 0.5%. All integer math,
deterministic, no randomness.

Practice-window result (kit engine, 2026-12-01 – 2026-12-04): **dev score
1.027759**, final BTC 1.048310, worst drawdown 1.96%, 14 trades.

## Run

```sh
node main.ts
```

Reads one JSON candle per line on stdin, answers each with one JSON
decision (`hold` / `buy` / `sell` with `pct`) on stdout. Requires Node 22+.

## License

MIT — see [LICENSE](LICENSE).
