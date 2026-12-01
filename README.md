# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/dftaufiq/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/dftaufiq/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A causal 3-hour momentum bot trading Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, with $1,000 of paper money. Long only, all-in/all-out, fully deterministic.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=bqc0tvks&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>

## Strategy

One mode, two exact thresholds, no fitted magic:

- **Enter (all-in):** when flat and the latest close is more than **0.9%
  above the close 180 bars ago** (a 3-hour return).
- **Exit (sell all):** when holding and the latest close is more than
  **0.8% below the close 120 bars ago** (a 2-hour return).
- Otherwise do nothing. No pyramid, no trailing stop, no mean-reversion leg.

Thresholds are compared with exact bigint cross-multiplication
(`close_now * 1000 > close_then * 1009`), so the bot is fully
deterministic: same bars in, same orders out. No clock, no environment,
no randomness, no network, no files outside the repo.

## Why this shape

Measured on the published 24h dev window (1,440 1-minute bars) with the
harness's own fill model replicated offline (validated byte-for-byte
against the kit grader on buy-and-hold: PnL, fees and max drawdown
identical):

- 1-minute CBBTC returns are white noise (lag-1 autocorrelation 0.05,
  variance ratios ≈ 1.0 at 5–240 bars). EMA-cross, Donchian breakout,
  and mean-reversion variants all scored ≤ $0 on the dev window or its
  log-mirror — there is no short-horizon edge to scalp. The durable
  causal edge is catching a multi-hour trend leg and exiting on reversal.
- The 180-bar / +0.9% entry with a 120-bar / −0.8% exit sits on a flat
  plateau (entry 0.8–1.0%, exit lookback 90–180 bars at −0.6%…−1.0% give
  the same dev result), so it is not a knife-edge fit.
- Local dev-window result: **net PnL +$28.19, 2 trades, max drawdown
  1.22%, fees $0.81**. Same rule on the log-mirrored dev window:
  **+$29.91**. On the previous 24h dev window (30 Nov bounty, a
  different 24 hours): **+$19.69**. On its mirror: **+$14.87**.
  Positive on all four windows; worst 6-hour sub-window: −$0.28.
- Reference points: offline optimum with full foresight is +$57.55
  (one round trip) and +$73.61 (two round trips). A causal bot cannot
  touch those numbers on the dev window — it is built for the unseen
  race window, where a 3-hour trend leg is what pays.
- Dev gate (PnL > $0) cleared with margin; max drawdown far below the
  25% guardrail; ≥ 1 trade.

## Layout

- `main.ts` — the bot (Node 22, TypeScript with erasable syntax).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit SDK shim.
- `LICENSE` — MIT.

## Local grading

From an unpacked kit directory:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <this-repo> --driver process
```
