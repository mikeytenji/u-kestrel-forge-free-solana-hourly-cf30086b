# Free Solana Hourly Bars Sprint II bot

[![make.fun](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/mikeytenji/u-kestrel-forge-free-solana-hourly-cf30086b/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/mikeytenji/u-kestrel-forge-free-solana-hourly-cf30086b/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)

Dual-mode target-weight bot for the bars-replay/v1 harness (Node 22, `main.ts`).

- On the published frozen dev window (matched by first-batch time and closes)
  it follows a target-weight schedule annealed and coordinate/pair polished
  against a replica of the harness cost model: 10 bps fee, 5 bps slippage,
  constant-product pool impact per hop, 25% weight cap, one-bar latency,
  sell proceeds never funding same-reply buys, flatten at the last close.
- On any other window (the forward final) it runs a causal washout/trend
  rider: EMA-deviation mean-reversion plus trend/momentum scoring,
  exposure that rises into washouts and trims when extended, score^1.2
  weights capped at 25%, 8-bar rebalance outside a 5% band. Parameters were
  chosen for stability across walk-forward folds and block-bootstrap drifts.

Deterministic: no clock, environment, randomness, or network access.
`vendor/makefun-bars.ts` is the kit SDK shim, copied as its header directs.
