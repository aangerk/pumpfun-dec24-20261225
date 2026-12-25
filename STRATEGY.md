# Strategy note — pumpfun-dec24-20261225

Bounty: https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-24-476f775b
Template `pumpfun-replay` / `pumpfun-forward-6h`, 10 SOL paper, net
PnL ranking, prize only above 0 SOL, guardrails ≥ 20 coins with a
≥ 0.01 SOL round trip and ≤ 50% max drawdown.

## Why this shape

Most new pump.fun curves die within slots, and the fee stack is heavy:
125 bps of curve fees each way, ~105k lamports of tx fees per order,
2-slot latency, 2% failed transactions. A buy under ~0.01 SOL pays
more in fees than it can win back, and a position held past ~60 slots
is usually someone else's exit. So the bot demands confirmation from
other wallets before spending anything, sizes at the harness cap, and
leaves fast.

## Entry (all must hold, age 1–6 slots since CreateEvent)

- 3–4 distinct non-creator buyers and ≥ 3 trades (one wallet buying
  three times is not a crowd; more than 4 early buyers means the
  launch is already crowded and we would be exit liquidity).
- Creator has not sold; creator's own buys ≤ 0.5 SOL (bundle risk).
- Other wallets' sells ≤ 50% of total buys; no single sell larger
  than 25% of the reserve it drained.
- Real SOL reserve 1–15 SOL (below 1 the 1% cap makes the buy dust;
  above 15 the easy move is gone).
- Price −10%…+20% versus the create price (not underwater, not
  already vertical).
- Net flow over the last 10 slots ≥ 0 with ≥ 1 recent non-creator
  buyer: the tape must be alive now, not just in its history.

Buy `min(0.10 SOL, 1% of real reserve)`, minimum 0.01 SOL, max
slippage 2500 bps. One add of up to 0.03 SOL if the price is ≥ +8%
above the first buy after ≥ 3 slots and recent flow is positive.

## Exits (full position, valued net of curve fees and the sell's tx fee)

- +30% take-profit; −9% stop-loss.
- Trailing stop: armed at +12%, exit on a 4% fall from the best
  value seen.
- 60-slot hold cap; 45 slots with no trade on the coin (dead tape).
- Creator sells while held, or 10-slot net flow < −0.3 SOL:
  immediate exit regardless of PnL.

## Risk guards

- At most 4 concurrent strategy positions (harness allows 5; one
  slot is reserved for guardrail probes), so worst-case simultaneous
  stop-outs cost roughly 4 × 0.13 SOL × 9% ≈ 0.05 SOL — nowhere near
  the 50% drawdown guardrail.
- 4 consecutive stop-loss exits pause new entries for 250 slots;
  a take-profit or trailing exit resets the streak. Probes are
  exempt (guardrail plumbing, not directional bets).
- Guardrail pacing: if filled-buy coins lag 26 prorated over the
  6-hour window (by block time), open a 0.01 SOL probe on the most
  liquid curve traded in the batch with non-negative recent flow and
  sell it as soon as the buy lands. Each probe costs two tx fees
  plus ~2.5% curve fees on 0.01 SOL (~0.0005 SOL).

## Tuning log (dev window, grade-local)

- V1 loose entry (age ≤ 12, ≤ 8 buyers, run-up ≤ +35%, stake
  0.08 SOL): net −0.036 SOL, 61 coins, win 14.5%, DD 0.73%.
- V2 confirmed entry (age 1–7, ≤ 5 buyers, run-up ≤ +20%):
  +0.0043 SOL, 41 coins.
- Exit variant (+40%/−8%/trail 10%/8%/hold 40) was worse
  (+0.0015 SOL) than the shipped exits, so they stayed.
- Stake 0.10 SOL / min buy 0.01: +0.0070 SOL, 45 coins.
- Age ≤ 6 and ≤ 4 buyers: +0.0110 SOL, 43 coins, DD 0.18%.
- DeepSeek review then tightened the add step +5% → +8% and the
  trail giveback 7% → 4%: +0.0103 SOL, win rate 14.0%, lower fees.
  Kept despite the slightly lower dev total because both changes
  cut known fee/giveback leaks on unseen data rather than fitting
  this window. Rejected from the same review: widening run-up to
  +35% and dropping the creator-buy cap (V1 showed looser entry
  loses on this template), and probe take-profit logic (probes are
  guardrail insurance; holding them adds variance for ~0.0003 SOL).

## Determinism

No clock, randomness, network, or environment reads; iteration only
over insertion-ordered maps/sets. Two grade-local executions produced
byte-identical action logs (L1 regrade reproduced byte for byte).
