# pumpfun-6h-paper-bot

[![make.fun · u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/Ezreal23/pumpfun-6h-paper-bot/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/Ezreal23/pumpfun-6h-paper-bot/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A make.fun entry for [Pump.fun 6H Paper Bot Sprint: Free Entry, Top 3 Win](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8): a Node 22 TypeScript bot (no dependencies, stdlib only) that paper-trades 10 SOL on a 6-hour pump.fun bonding-curve replay, ranked by net PnL. It buys new launches only once the crowd confirms them, pyramids into strength, and lets the rare big runners ride under a trailing stop.

## How it works

- **Entry (Confirm-and-Ride)**: a coin is watched from its CreateEvent. A first buy is decided only in slots 4–60 after creation, when: the price is up 5–40% from create (never chase a big run-up — coins whose creator bought >2.5 SOL are already +77% by age 10 and then dump), at least 7 distinct non-creator buyers have shown up, net flow is positive, buyers are still accelerating (at least 2 in the last 10 slots and at least half as many as in the 10 before), and the creator has not sold. First tranche 0.1 SOL (capped at 1% of the real SOL reserve per reply).
- **Pyramid**: up to 2 adds of 0.1 SOL, each only when the price is at least 10% above the previous buy's decision price and flow is still positive. Winners get up to ~0.3 SOL of exposure; losers stay small.
- **Exit**: bank 40% at +60%; a trailing stop (armed at +30%, exits on a 15% pullback from the best value) lets the rare +400–900% runners ride; hard stop −20%; leave at once if the creator sells; never hold past 240 slots; exit if no trade for 120 slots.
- **Determinism**: a pure function of the batches — no clock, no randomness, no I/O. Orders are at most 16 per batch, at most 5 open positions.

## Why this shape

Measured on the kit's 24-hour dev window (1,222 in-universe coins): buying the creator's own pump loses (73% hit a −15% stop); the moderate-creator-buy + growing-crowd bucket was the only entry bucket that was positive; and the profit is tail-driven — a few coins run +400–900% while most lose a little — so the bot is built to lose small on the many and ride the few. Both shipped pilot baselines lose on the dev window (momentum −9.39 SOL, sniper −0.49 SOL).

## Dev-window results (local replay, kit simulator)

| | Net PnL | Coins | Fills | Max drawdown |
|---|---|---|---|---|
| This bot | **+0.58 SOL** | 185 | 487 | 7.3% |
| Pilot sniper | −0.49 SOL | 353 | 847 | 5.3% |
| Pilot momentum | −9.39 SOL | 48 | 410 | 95.0% |

185 coins in 24 h is ~46 in the 6-hour final window, comfortably above the 20-coin guardrail (each round trip ≥ 0.01 SOL).

## Run it

```sh
node main.ts
```

The grader runs `node /bot/main.ts`; the bot speaks agent-fun/replay/v2 on stdin/stdout via the vendored SDK shim (`vendor/makefun-bot.ts`).
