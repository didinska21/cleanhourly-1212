# CleanWashout — Clean Washout Ladder + Regime Tilt, Hourly Solana Paper Bot

[![make.fun](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/didinska21/cleanhourly-1212/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-7ff27998/didinska21/cleanhourly-1212/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-7ff27998)

A deterministic paper-trading bot for make.fun's `solana-bars-1h`
replay: $10,000 of paper money across seven Solana assets (FARTCOIN,
JITOSOL, POPCAT, RAY, SOL, WETH, WIF) on hourly bars, ranked by net
PnL over a 72-hour forward window, with a placement only for beating
the house equal-weight buy-and-hold baseline. Paper only — no real
funds, no trading API, no key, no network access.

## Why this shape — the winner study

Finished editions of this family split by regime. Two down finals
(buy-and-hold **-6.19%** and **-4.97%**) were won by near-cash books
(**-$1.56** and **-$0.05**). The latest final rose **+11.48%** and
**no entrant beat buy-and-hold** — the winner captured +4.59% because
every book was too defensive for too long. This edition's dev
leaderboard is topped by fitted dev schedules plus a causal washout
rider; the schedule cannot transfer to the unseen final, so this
entry ships only the causal washout/trend logic, in a cleaner,
lower-churn form:

- **Regime-adaptive exposure.** A 7% probe basket by default —
  near-cash in a falling final — rising toward 95% only when 12h
  breadth and the median volatility-normalized 6h/12h/24h momentum
  score confirm an uptrend, ramped 35% before bar 12 and 65% before
  bar 24.
- **Core-and-tilt book.** In trend mode: 35% equal-weight core plus a
  65% softmax relative-strength tilt capped at 24% per asset —
  concentration is the structural alpha over buy-and-hold in a rally.
- **Clean washout ladder.** An asset down more than 5% over 24h and
  turning up over 2h gets a 5% dip probe (up to 3 names), decided
  only from past bars.
- **Clean execution.** 5-bar rebalance, 4.5% hysteresis band, -8%
  per-position stop, tiered drawdown guard, and trade pacing for the
  >=8-trade guardrail (fees are 10 bps + 5 bps slippage + impact).

## Practice numbers (honest)

Harness-like simulator with fees, on the kit dev window (136 hourly
bars, a down tape): **net -$548 vs buy-and-hold -$902** (margin
**+$354**, 25 trades). Rolling 72-bar windows beat buy-and-hold
**7/9**, mean margin **+$163**. Mirror-rally tape: **+$69 vs
buy-and-hold +$913** — a straight melt-up still favours buy-and-hold
because confirmation takes bars; stated, not hidden. Synthetic
regimes (6 x 40 seeds): beat buy-and-hold **107/240** — down and
crash tapes almost always, melt-up almost never.

Run it with `node main.ts` (Node 22.18+, no dependencies, no network,
no clock, no random — two executions are byte-identical). The wire
protocol is spoken by the vendored shim in `vendor/makefun-bars.ts`
(`sdk/makefun-bars.ts` from the competition kit, byte-identical).
Local harness-style check: fed the kit dev window as hello + 136
batches twice — 136 replies each run, byte-identical output.
