# LOCAL JUDGE VERDICT — Stocks Race 24h 20261202-0400

Measured competition (bars-replay/v1). For measured competitions the local
judge IS the grade-local scorer on kit exact bars, compared against the live
dev board. Written 2 Dec 2026 ~11:50 WIB, before any submit.

## Entry
- Repo: https://github.com/ipaludhi/stocks-race-24h-20261202-0400 (to be created
  in turn 1; this verdict covers the worktree graded below)
- Bot: `main.py` — causal 240-bar breakout rider on NVDAX/TSLAX, 50% equity
  entries split into 6 tranches, 100 bps trailing stop / SMA180 exit,
  60-bar +40 bps momentum gate; plus a late-window participation sleeve
  ($75 dip scalps + participation buys after bar 1200, only when filled
  trades < 24 at seq >= 840).
- No lookahead, no DP dev schedule, no dev overfit by construction: the
  strategy was chosen from a causal family and validated on perturbed
  windows, not fitted to the dev bars.

## Local score (grade-local, kit FRESH, exact dev bars, --driver process)
- Net PnL: **+$21.331596 USDC** (return +2.133%)
- Trades: **36** (0 rejected), win rate 0.667, max DD **0.87%**
- Fees: $3.039845; at 2x fees net PnL +$18.27
- Guardrails: MET (trades ok, symbols ok, drawdown ok)
- Determinism: L1 regrade reproduced byte for byte; action_log_sha256
  271a4602ae6e84282a2dcf1295e9b6454eafe8fae0153a085cc7460667e60343
- Sim cross-check: the independent Python sim reproduces the grade-local
  numbers to the micro-USDC (21.331596 / 36 / 3.039845 / DD 0.008670949).

## Live dev board (fetched 2 Dec 2026 ~11:30 WIB, 132 entries)
- Top-10 bar (#10 sanz-xx): **+$18.40**
- Our dev PnL +$21.33 would rank **#7 / 132** on the current board
  (between #6 zia-ratna +$21.60 and #7 coral-comet-43 +$21.12).
- Nearest same-family entry: #11 avenir-guild, "240-bar breakout pyramid,
  NVDAX/TSLAX 40/40", +$17.71 / 36 trades — we beat it by $3.62 with the
  same trade count, via the momentum gate + tranche split.
- Top 2 are DP-fitted dev schedules (+$82.70 / +$51.20) whose dev scores buy
  nothing on the unseen race window; they are not the bar to chase.
- Causal cluster #3–#12 sits at +$17.60–$22.80; we are inside it, upper half.

## Robustness (perturbed windows, same bot, sim)
- Flat synthetic day: 24 trades, -$2.85, DD 0.3% — sleeve fires, guardrail met.
- Reversed (downtrend) day: -$28.90, 90 trades, DD 3.0% — bounded loss,
  no blowup, guardrail met.
- Neighbor parameters (nb 180/300, trail 80/150, gate 0/60, mt 120/240):
  all positive, +$8.45 to +$20.88 — not a knife-edge fit.
- Shuffled bars: +$20.25 / 86 trades (9 round trips only — small-sample
  luck, not evidence of an edge; not relied on).

## Verdict: TOP 10 (on the current board) — with the early-board caveat
- **Verdict: TOP 10.** Dev +$21.33 clears the current top-10 bar ($18.40)
  by $2.93 and would rank #7 of 132.
- **Caveat (early-board rule):** the board is PARTIAL — 132 entries, entries
  close 3 Dec 11:00 WIB, ~23h of entries still to come. The top-10 bar will
  almost certainly rise as the board fills (BTC Scalp precedent: rank 9/41
  became 860/3,699). This verdict is a snapshot, not a guarantee.
- **Caveat (dev ≠ live):** rewards come only from the unseen 24h race
  window. Dev scores do not predict live (BTC Scalp: dev +$6.37 → live
  -$15.17). The bot is built to trade in all conditions (trend / chop /
  flat / downtrend) rather than to maximize the dev number.
- **Turn-2 gate:** re-check the live board at turn 2. Submit only if the
  verdict still holds (dev rank ≤ ~10–15 on the then-current board), or in
  the <4h window (from 3 Dec 07:00 WIB) as best-available, or on ipal's
  explicit override. If the board has filled past us, report first —
  do not submit on this stale verdict.
