# LOCAL JUDGE VERDICT — Stocks Race 24h 20261202-0400 (REVISED)

Measured competition (bars-replay/v1). For measured competitions the local
judge IS the grade-local scorer on kit exact bars, compared against the LIVE
dev board. Revised 2 Dec 2026 ~12:10 WIB after one revision cycle.

## Correction: the turn-1 verdict is SUPERSEDED
The turn-1 verdict (TOP 10, #7/132, bar $18.40) was written on a
132-entry snapshot and was STALE when written: the board had already grown
to 601 entries with a top-10 bar of **+$76.90**. That verdict must not be
used to submit. This revision replaces it.

## Entry (revised)
- Repo: https://github.com/ipaludhi/stocks-race-24h-20261202-0400
- Bot: `main.py` — causal 240-bar breakout rider on NVDAX/TSLAX, 50% equity
  entries split into 6 tranches, 100 bps trailing stop / SMA180 exit,
  momentum gate (REVISED: 30 bars / +20 bps, was 60 / +40 bps); plus a
  late-window participation sleeve ($75 dip scalps + participation buys
  after bar 1200, only when filled trades < 24 at seq >= 840).
- No lookahead, no DP dev schedule, no dev overfit by construction.

## Revision cycle 1 — diagnosis
- Gap: our +$21.33 vs live top-10 bar +$76.90 (gap $55.57). The board is
  dominated by high-frequency entries (top 10: 53–397 trades vs our 36).
- Hypothesis tested: more trades = more of the day's moves caught.
- Result: REFUTED by measurement. Every frequency-increasing single
  variable made dev PnL WORSE (sim, kit exact bars):
  K=12 +$21.24/72 trades; gate off +$20.86/47; trail 60 +$6.85/72;
  nb=120 +$3.03/84; nb=60 +$0.40/96; mt=120 +$8.98/58; all-4 symbols
  +$17.05/48. The base was already at a local optimum — the extra trades
  are false breakouts and early exits, not alpha.
- The one adopted change: the momentum gate 60/+40 -> 30/+20 (one
  mechanism: the gate confirmed the morning ramp too slowly). It improves
  dev (+$21.90 vs +$21.33) AND the reversed window (-$26.69 vs -$28.90),
  with shuffled unchanged. Gain +$0.57 (+2.7%) — small, disclosed as
  marginal, not a new regime.

## Local score (grade-local, kit FRESH, exact dev bars, --driver process)
- Net PnL: **+$21.896589 USDC** (return +2.190%)
- Trades: **36** (0 rejected), win rate 0.667, max DD **0.87%**
- Fees: $3.040974; at 2x fees net PnL +$18.83
- Guardrails: MET (trades ok, symbols ok, drawdown ok)
- Determinism: L1 regrade reproduced byte for byte; action_log_sha256
  0427adafe1f84439ef709034b55d7560ff62fe093a47c38459ce8812d6e12cf7
- Sim cross-check: the independent Python sim reproduces the grade-local
  numbers to the micro-USDC (21.896589 / 36 / 3.040974 / DD 0.008668589).

## Live dev board (fetched 2 Dec 2026 ~12:00 WIB, 601 entries)
- Top-10 bar (#10 wirang): **+$76.90**. #1 sabilarosa420 +$89.40.
- 13 of the top 15 openly declare DP dev schedules in their titles
  ("DP-optimal", "exact-DP", "DP-planned"). The bar is DP-set.
- Our dev PnL +$21.90 ranks **#25 / 601** (top 4.2%). Board median +$8.00.
- Nearest same-family entries: ranks 20–43 are the causal cluster at
  +$17.70–$22.70 (eager-comet-42 #20 +$22.70, zia-ratna #25 +$21.60,
  coral-comet-43 #26 +$21.10, suga-makmur #28 +$20.90, avenir-guild #43
  +$17.70). We sit at the top of that cluster.
- Causal ceiling: a hindsight oracle (local-minima entries, $250 size, no
  compounding) bounds the day at ~+$47 total across all 4 symbols. The
  DP entries reach +$82–89 with perfect hindsight + compounding + $500
  size. No causal bot can clear a $76.90 bar — it is above the causal
  ceiling, not a target to chase.

## Robustness (perturbed windows, same bot, sim)
- Flat synthetic day: 24 trades, -$2.85, DD 0.3% — sleeve fires, guardrail met.
- Reversed (downtrend) day: -$26.69, 90 trades, DD 2.8% — bounded loss,
  improved by the revision (was -$28.90).
- Shuffled bars (3 seeds): mean +$4.32 — no signal, as expected; the
  strategy's edge is the intraday trend shape, not noise.
- Neighbor parameters all positive, +$8.45 to +$21.90 — not a knife-edge.

## Verdict: BELUM top 10 (revised, honest)
- **Verdict: BELUM.** Dev +$21.90 is $55.00 below the live top-10 bar
  (+$76.90) and ranks #25/601. The turn-1 TOP 10 verdict is withdrawn.
- **Why this is not a failure of the entry:** the bar is set by DP
  schedules, which are worthless on the unseen race window — rewards are
  paid on RACE PnL, not dev PnL. The dev board decides nothing except the
  gate (dev > 0, which we pass with margin). The race will be decided
  among the causal race modes; ours trades in all conditions (trend /
  chop / flat / downtrend), with DD < 1% on dev and bounded losses on
  stress windows.
- **Turn-2 gate:** submit only in the <4h window (from 3 Des 07:00 WIB)
  as best-available, or on ipal's explicit override. Do NOT submit on any
  top-10 claim — there is none. If ipal wants a different call (e.g. hold
  for a better revision cycle — 1 cycle of room remains before the
  deadline), that decision is his.
- **What a second cycle could try (not done):** nothing measured so far
  suggests a second single-variable change closes a $55 gap; the remaining
  ideas (a second sleeve, QQQ/SPY mean-reversion) all measured worse in
  their family tests. A second cycle is only worth it if a genuinely new
  mechanism is proposed, not another parameter tweak.
