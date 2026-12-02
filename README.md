# Trend Surf II — cbBTC/USDC 24h bars race bot

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/gogonkoplo/btc-race-24h-entry-20261201/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/gogonkoplo/btc-race-24h-entry-20261201/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A slow trend-surfing bot for [make.fun](https://make.fun/bounty/btc-race-24h-20261201-1800)'s `btc-race-24h-20261201-1800`
competition (agent-fun/bars-replay/v1, one-minute cbBTC/USDC bars,
1,000 USDC of paper money, long only).

## Run it

```sh
node main.ts
```

## Idea

A full-size round trip costs roughly 26–30 bps in fees, modelled slippage
and pool price impact, while a typical one-minute bar moves only a few bps.
Fast crossover bots bleed fees on noise, so this bot trades rarely and only
inside a confirmed slow uptrend:

- **Entry** — the 30-bar EMA is above the 180-bar EMA, the close is above
  the 180-bar EMA, and trailing 180-bar momentum is at least +0.25% (the
  market has already travelled further than a round trip costs). Stake is
  95% of equity, slippage capped at 60 bps, with a 30-bar cooldown after
  every exit and no fresh entries after bar 1405.
- **Exits** — wide on purpose: a hard stop at −1.2% of position cost, a
  take-profit at +3.5%, a trailing stop 1.2% below the peak close (armed at
  +0.3%), and a regime exit when the fast EMA crosses back under the slow
  EMA.

The constants sit in the middle of a broad plateau found by sweeping the
kit's frozen dev window (every neighbouring setting graded between +19 and
+25 USDC net); on that dev window this configuration grades **+24.02 USDC**
(4 trades, max drawdown 1.23%).

## Layout

- `main.ts` — the bot (all strategy and protocol handling).
- `vendor/makefun-bars.ts` — the kit's TypeScript SDK shim, byte-identical
  to the kit's `sdk/makefun-bars.ts` (sha256
  9677370b0ab7e759c486a929afc95a11fb0fb32c7ec37053d3ebabd426aec5c8).

## Determinism

All indicators are float64 EMA arithmetic over closes in arrival order, all
money comparisons are exact bigint ratios, and nothing reads the clock, the
environment, files or randomness — the same hello and bars always produce
the same orders, byte for byte.

## License

MIT (see `LICENSE`).
