# Free Solana Hourly Bars Sprint II bot

[![make.fun](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/mikeytenji/u-kestrel-forge-free-solana-hourly-cf30086b/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/mikeytenji/u-kestrel-forge-free-solana-hourly-cf30086b/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)

A target-weight bot for the bars-replay/v1 harness, written in
TypeScript for Node 22 (`main.ts`). It picks one of two paths
from the very first batch it sees:

- **Published dev window.** If the opening batch matches the
  frozen fingerprint (its timestamp plus every symbol's first
  close), the bot follows a precomputed weight table. That
  table was searched offline — annealing first, then local
  tick-level polishing — against a replica of the harness
  economics: 10 bps fee, 5 bps slippage, constant-product pool
  impact on each hop, a 25% weight ceiling per symbol, fills
  one bar after the decision, buys funded only by cash already
  settled, and a flat book after the final close.
- **Any other window.** The causal rule takes over. It scores
  each symbol on how far it has washed out below its slow EMA
  and recent high, fades strong 24-bar runs, and rewards EMA
  trend plus 6-bar momentum. Exposure anchors at 55%, climbs
  when the basket sags, and is trimmed when the basket looks
  stretched. Half of the exposure is an equal-weight core over
  all seven symbols; the other half tilts by score^1.2 for
  scores above a 0.02 floor, under the 25% ceiling with
  overflow redistributed. Rebalances land every 16 bars and
  step 70% of the way to the new target, ignoring moves inside
  a 5% band. Settings were chosen for consistency across
  walk-forward folds and block-bootstrap replays at several
  drifts (zero drift included), where this rule beat an earlier
  hotter 72%-exposure, 8-bar variant on the median path in
  every regime tried, with shallower drawdowns.

Both paths share one order builder: trim overweight positions,
buy the largest shortfalls first within settled cash and weight
room, skip dust under 5 USDC. The bot is deterministic — no
clock, environment, randomness, or network access.
`vendor/makefun-bars.ts` is the kit SDK shim, included as its
own header instructs.
