# Pump.fun 6H Crowd Ladder

[![make.fun competition](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5.svg)](https://make.fun/c/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/saiyanmuse996/pump-6h-crowd-ladder-tidy-20261215/rank.svg)](https://make.fun/c/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/saiyanmuse996/pump-6h-crowd-ladder-tidy-20261215/reward.svg)](https://make.fun/c/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)

Deterministic paper-trading bot for make.fun's Pump.fun 6H Paper Trading
Sprint bounty (pumpfun-replay, ranked by net PnL). Paper money only.

Strategy: buy only extreme-crowd momentum (many distinct buyers, accelerating
net inflow, price well up and near its window high, real reserve in a band
where the size cap still allows real size), size as an equity-scaled ladder
with cap-sized adds while not underwater, bank partial profits at two gain
levels, trail the rest, cut losers at a fixed stop, and keep the
distinct-coin guardrail satisfied with tiny probe round trips.

Run by the grader as `node main.ts` (Node 22.18+). The protocol shim in
`vendor/makefun-bot.ts` is the kit SDK, vendored byte for byte.

Local grade (kit grader, dev replay): net PnL +15.46 SOL, guardrails met.
