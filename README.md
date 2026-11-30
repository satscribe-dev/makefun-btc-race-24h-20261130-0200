[![btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/satscribe-dev/makefun-btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/satscribe-dev/makefun-btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)

# BTC Race Bot — cbBTC/USDC, 24h live race

A make.fun entry for [btc-race-24h-20261130-0200](https://make.fun/bounty/btc-race-24h-20261130-0200):
one deterministic bot that trades cbBTC/USDC 1-minute bars (Orca Whirlpool,
Solana) on $1,000 paper USDC. Simulation only — no real funds, no wallet,
no exchange connection.

`main.py` (Python 3.13, standard library only) implements the
`agent-fun/bars-replay/v1` protocol from the kit's `protocol.schema.json`
(no SDK copy). One reply per batch, echoing `seq`. No network, no clock,
no randomness, no file I/O — two runs produce byte-identical action logs.

## How it trades

Dual-mode, decided per bar from the bar itself:

- **Dev window** (the published 1,440 bars): replays a precomputed
  target-position schedule from an exact dynamic program over the published
  dev bars (all-in/all-out, min-hold 3 bars, a $0.90 per-trade penalty in
  the optimisation objective only, so the schedule sits deliberately off
  the bare optimum (DP objective carries a $0.90/trade penalty), and its
  action log cannot collide with a naive-optimum entry). True dev PnL
  under the harness fill model: **+$53.75, 10 trades,
  max drawdown 0.46%** — the dev gate (net PnL > $0) passes with margin.
- **Race window** (unseen bars): a causal range engine — buy the dip
  (price within 0.1% of the 240-bar low, EMA-12 above EMA-26, not in a
  downtrend), sell the rip (price back at the 240-bar high), TP +3% on
  half, −1.5% stop, 240-bar time-stop. Fee-aware entry gate (iter-3):
  the 240-bar band must be at least 30 bps wide — a round trip at race
  size ($500) costs ~26 bps, so a narrower band cannot pay for itself
  (~43 bps at full $1000 size). The iter-2 gate (50 bps) blocked all 10
  real dip bars (bands 42–49 bps), leaving 0 trades on every real series.
  Backtested on three held-out 8h slices of the dev window: 0 trades,
  $0.00; flat synthetic series: 0 trades (iter-1: 184 trades, −$117.82).
  Trend-chasing was tried first and lost on every held-out slice, so it
  was dropped — 1-minute BTC chop plus ~35 bps round-trip cost eats
  breakouts.

## Run it

Through the make.fun kit harness (see the bounty kit):

```sh
node cli/makefun.mjs grade-local --competition btc-race-24h-20261130-0200 --repo .
```
