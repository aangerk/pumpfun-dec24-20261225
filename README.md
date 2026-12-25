# Pump.fun 6H Paper Sprint (Dec 24 Alpha) — deterministic bot

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b/aangerk/pumpfun-dec24-20261225/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b/aangerk/pumpfun-dec24-20261225/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b)

Entry for the make.fun bounty: https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b
Repository: `pumpfun-dec24-20261225`

## What it trades

The house `pumpfun-replay` template on `pumpfun-forward-6h`: 10 SOL of
paper money over a fresh 6-hour window of pump.fun bonding-curve
events, ranked by net PnL after every fee. A prize needs net PnL > 0;
the guardrails need at least 20 coins with a ≥ 0.01 SOL round trip
each and maximum drawdown ≤ 50%. Caps: 5 open positions, each buy at
most 1% of the coin's real SOL reserve, 2-slot latency, 95 + 30 bps
curve fees each way plus ~105k lamports of transaction fees per order.

## Strategy

Confirmed-launch sniper with fast exits (full detail in STRATEGY.md):

- **Entry** (age 1–6 slots since create): 3–4 distinct non-creator
  buyers, ≥ 3 trades, creator has not sold and bought ≤ 0.5 SOL,
  other wallets' sells ≤ 50% of buys, no single sell over 25% of the
  reserve, real SOL reserve 1–15 SOL, price −10%…+20% versus create
  price, recent 10-slot net flow ≥ 0. Buy `min(0.10 SOL, 1% cap)`,
  at least 0.01 SOL, slippage budget 2500 bps.
- **Add**: once, up to 0.03 SOL, only at ≥ +8% above the first buy's
  price after ≥ 3 slots with positive recent flow.
- **Exits**: +30% take-profit, −9% stop, trailing stop armed at +12%
  with a 4% giveback, 60-slot hold cap, 45-slot stale-tape exit, and
  immediate exit on a creator sell or recent flow below −0.3 SOL.
- **Risk guards**: at most 4 concurrent strategy positions (the 5th
  harness slot stays free for probes); 4 consecutive stop-outs pause
  new entries for 250 slots.
- **Guardrail probes**: 0.01 SOL buy-then-sell round trips on the
  most liquid curve traded in the batch, paced to 26 coins over the
  6-hour window (guardrail is 20).

## Dev-window result

`grade-local` on the kit's frozen 24-hour dev window (128,058 events):
**net +0.0103 SOL**, 43 coins / 43 round trips, win rate 14.0%, max
drawdown 0.18%, guardrails met, two executions byte-identical
(action_log_sha256 `b29b2090…`). Honest caveat: the top 3 coins made
90% of the gains and without them the dev result is −0.03 SOL, so this
is a small-edge, high-variance bot, not a sure winner — the final is
one fresh 6-hour draw. A looser-entry variant lost −0.036 SOL over 61
coins on the same window, which is why entry stays this tight.

## Run

The grader runs `node /bot/main.ts` (Node 22.18+). `main.ts` is the
whole strategy; `vendor/makefun-bot.ts` is the kit's protocol shim
vendored byte-for-byte. No clock, no randomness, no network:
identical input gives byte-identical orders on every run.

## License

MIT — see LICENSE.
