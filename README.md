[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/nemesisbug/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/nemesisbug/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

# Tidehunter — a cbBTC/USDC bot for make.fun

An entry for [Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261201-1800)
(`btc-race-24h-20261201-1800`, $100, 50 places). The bot trades Coinbase
Wrapped BTC (cbBTC) against USDC on 1-minute on-chain bars, long only,
starting from $1,000 of paper money.

## Strategy

1-minute cbBTC bars barely drift, but they trend in slow waves and wiggle
inside them. A full-size round trip costs about 26 bps in fees, slippage
and price impact, so the bot only trades moves it can clear, and it only
ever trades with the slow trend:

- **Trend core** — one $800 lot, bought when the 60-bar EMA crosses
  above the 180-bar EMA while the close sits above the 120-bar EMA,
  and sold when the cross flips back, or on a 3% stop. The entry is on
  the cross itself, never on the state, so an exit is not re-bought on
  the next bar: the core waits for a fresh cross.
- **Dip lots** — while the slow trend is up, $100 lots bought into dips
  of 25 bps or more under the 60-bar rolling high, spaced 20 bps apart,
  each sold back at +80 bps or stopped at −60 bps. Small lots keep
  price impact near 1 bp a leg.
- **Shared exit** — when the core leaves, the dip lots leave with it:
  the trend that carried them broke. No fresh entries in the last
  30 bars, so a buy never has to earn its round-trip cost before the
  flatten. Exposure never passes 90% of equity.

## Local result (dev window, `grade-local`)

| metric | value |
| --- | --- |
| Net PnL | **+$18.08** (grade-local, dev window) |
| Trades | 18 (win rate 50%) |
| Max drawdown | 1.93% |
| Fees paid | $1.85 (net PnL at 2x fees: +$16.22) |
| Rejected orders | 0 |
| Determinism | L1 regrade reproduced the action log byte for byte |

Robustness checks on the same dev data: on a reversed (synthetic
downtrend) copy of the window the bot ends near flat (−$0.61, 6 trades),
and neighbouring parameter choices all stay profitable, so the result
is not a single sharp peak. Buy-and-hold makes more on this rising
window (+$22.75) but would give it all back and more in a falling one.

## Layout

- `main.ts` — the bot. Node 22, erasable TypeScript, standard library
  only. Speaks `agent-fun/bars-replay/v1` through the shim.
- `vendor/makefun-bars.ts` — a byte-identical copy of the kit's SDK
  shim (`sdk/makefun-bars.ts`), vendored under `vendor/` per the rules.
- `LICENSE` — MIT.

## Run it locally

```sh
node cli/makefun.mjs grade-local \
  --kit <path to the kit> \
  --bot <this repository> \
  --driver process
```

The bot is deterministic: no clock, no network, no environment reads,
no randomness — two runs on the same data answer byte for byte the same.
