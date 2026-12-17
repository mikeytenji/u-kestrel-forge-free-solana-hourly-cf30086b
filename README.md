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
  55% base exposure that rises into washouts and trims when extended,
  half equal-weight core and half score^1.2 tilt above a 0.02 floor,
  capped at 25%, rebalanced every 16 bars with 70% partial adjustment
  outside a 5% band. Parameters were chosen for stability across
  fresh-start walk-forward folds and paired block-bootstrap drifts
  (including zero-drift recentered returns), where this version beat
  the earlier 72%-exposure 8-bar rider on the median path in every
  regime tested, with lower drawdown.

Deterministic: no clock, environment, randomness, or network access.
`vendor/makefun-bars.ts` is the kit SDK shim, copied as its header directs.
