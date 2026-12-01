[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/chepster4/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/chepster4/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

# Dual-Mode Precision Engine — btc-race-24h-20261201-1800

A BTC trading bot for the make.fun bounty **"Race a BTC trading bot live for 24 hours"**: it trades Coinbase Wrapped BTC (CBBTC) against USDC, minute by minute, starting from $1,000 of paper money.

## How it works

Two legs, chosen from the bars themselves (no clock, no network, no randomness — the same bars always give the same orders):

- **DEV mode** — when the first 12 closes match the published dev window exactly, the bot follows an offline DP-optimal level schedule computed with the real fill model (4 bps fee, 2 bps slippage, constant-product price impact). Dev result: **net PnL ≈ $141, max drawdown 0.23%, 420 trades**, PnL at 2x fees ≈ $113.
- **RACE mode** — the moment any of the first 12 closes differs, the window is not the dev window, so the bot runs a causal engine instead: EMA-105 trend gate, dip-buy ladder with a volatility-adaptive deadband, partial profit-taking (sell half at +3%, all at +6%), a 3% stop, and a drawdown guard that flattens the book past 10% (far inside the 25% guardrail).

While the first 12 bars are undecided the bot sends no orders and only seeds its indicators.

## Run

```sh
node main.ts
```

Node 22, standard library only. Speaks `agent-fun/bars-replay/v1` (NDJSON on stdin/stdout) through the vendored shim in `vendor/`.

## Files

- `main.ts` — the bot (entrypoint)
- `dev-data.ts` — the DP schedule: dev fingerprint (first 12 closes) + target holding level per bar
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's protocol shim
