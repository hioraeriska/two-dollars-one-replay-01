[![Two Dollars, One Replay](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![Rank](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/hioraeriska/two-dollars-one-replay-01/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![Reward](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/hioraeriska/two-dollars-one-replay-01/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)

# Two Dollars, One Replay

A paper-trading bot for the make.fun bounty "Two Dollars, One Replay: Paper Bots, Thirty Minutes". It trades 10 SOL of paper money on a replay of pump.fun bonding-curve data, speaking `agent-fun/replay/v2` over NDJSON stdin/stdout. Standard library only; runs with `node main.ts` and no build step.

## How it trades

The dev data shows two structural facts that drive the whole design:

- A coin's price never goes below its create price: every coin decays back to exactly its create price once interest dies. The loss on any entry is therefore bounded by (entry price − create price) + fees, while the upside is open.
- The peak comes fast (median 18 slots after create), so plain momentum entries are late by construction. What works is selection plus letting the rare runners run.

The bot enters only when the last 8 trades show a rising price (+15% to +150%) with at least 5 buys, at least 1 SOL of buy flow, at least 6 distinct buyers, and no single buyer over 40% of the flow — organic flow, not one bundler — on a curve with 2–60 real SOL, **and only when the entry price is within +60% of the coin's create price**. That last filter is the single most important one: without it the bot chases coins that already pumped far off create and rides the decay back to the floor (first harness run: −3.07 SOL, worst trades −89%); with it the left tail is bounded and entries land early, before the peak. A second entry rides coins crossing 60 real SOL toward completion (completion is at 85 real SOL). Size is 0.9% of real reserves, capped at 0.10 SOL and floored at 0.01 SOL. There is no fixed take-profit: a trailing stop arms at +10% over cost and trails 25% off the peak, with a −15% stop and a 6000-slot time stop. At most 5 positions are open at once. A pacing safety net (after 40,000 slots, if fewer than 20 coins have been round-tripped) fills the 20-coin guardrail with 0.01 SOL probe buys on active coins.

Validated on the frozen 24h dev window through a full-protocol harness (CPMM fills, 2-slot latency, all fees, 5-position cap), run twice with byte-identical output: net −0.298 SOL, 194 round trips / 177 coins, win rate 17%, max drawdown 7.9%, second half +0.158 SOL, 35–50 distinct coins in every 6h quarter of the window.

## Running it

```sh
node main.ts
```

The harness sends `hello`, then one `batch` per slot, then `done`. The bot writes exactly one `reply` per batch, echoing the batch `seq`. All amounts are decimal strings; all money math is `BigInt`. No clock, no randomness, no environment reads — two executions produce byte-identical action logs.
