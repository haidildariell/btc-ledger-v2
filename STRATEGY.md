# Strategy — BTC Ledger v2

Paper-trade ETH, SOL and RAY against BTC over 288 fifteen-minute candles. Start: 1 BTC.
Fee 0.3% per fill; an order's pct (20–100) is a share of total holdings; score = final BTC ×
(1 − worst peak-to-trough drawdown of the step-close equity curve). The final window is unseen
future data, so this entry is built for robustness first and practice-window fit second.

## Design

One position at a time, two engines, strict priority:

1. Core (priority). ETH is the smoothest asset in the universe (practice max drawdown 1.81%,
   vs 3.60% SOL and 4.73% RAY). The core buys ETH at 100% as soon as at least 4 candles have
   printed, the close is within 0.6% of the 96-candle high, and the 48-candle return is not
   below −0.5% — i.e. it joins an intact uptrend immediately instead of waiting for a dip that
   may never come. It then simply holds. A drawdown brake sells 100% if a close breaks 2.2%
   under the position's peak close. After one brake exit the core never re-enters: in crash and
   declining-market stress tests, re-entries systematically bought local spikes and bled fees.
2. Ramp overlay (only while completely flat). The practice rally ignited market-wide: at the
   real ignition all three assets crossed +1% on 24-candle returns within a step of each other,
   while every earlier single-asset breakout failed. So the overlay requires breadth — at
   least 2 assets (3 after a brake exit) with 24-candle returns above +1.0% — plus the traded
   asset's own 48-candle return above +1.5%, and buys the strongest asset (volatility-normalized
   24+48-candle momentum) at 100%. Exits: 2.5% hard stop under the entry fill, 2.5% trailing
   stop under the peak close, or momentum death (24-candle return below −1%).
3. Participation fallback. If no trade has filled by line 780 of 864, one 20% ETH buy
   guarantees the at-least-one-filled-trade prize bar.

The bot keeps an exact integer mirror of the ledger — fills at next-candle opens, fee
accounting, pending-order sizing identical to the engine's — so a buy never overdraws the BTC
balance and never falls under the 20% minimum after the free-BTC cap.

## Validation (practice window, exact integer accounting, kit engine)

- Full window: score 1.0702 BTC (final 1.0899, worst drawdown 1.81%, 1 trade, fees 0.63%).
  Verified end-to-end through the kit's own ledger engine: 1,070,181,925,829 pBTC.
- Walk-forward, five 96-step windows (cold start each): 0.9779 / 0.9737 / 0.9891 / 1.0143 /
  1.0686 — worst 0.9737, mean 1.0047. Expanding windows: worst 0.9783.
- Synthetic stress (insurance paths the practice window never triggers): reversed market
  0.9409, sign-flipped 0.9401, block-shuffled chop 1.0614, injected −8% crash 0.9615 with the
  final balance back above 1.0, driftless noise 0.9901. (Buy-and-hold ETH scores 0.8166 on the
  reversed and flipped windows.)
- Determinism: two grader-style runs (`python3 -P -s`) produce byte-identical output;
  malformed, missing-candle and truncated streams are answered in lockstep without crashing.
- Parameters sit on broad plateaus (sensitivity sweep): warm 2–8, near-high band, hurdles and
  stops can each move ±50% with the practice score unchanged or nearly so; the 2.2% brake is
  the one tuned edge — 1.8% fires inside the practice window's own noise, 2.8%+ weakens the
  decline protection.

## What was rejected, and why

- Schedule/beam search over candle indices: fits the practice path, fails walk-forward.
- Pure cross-sectional momentum and Donchian breakouts: in this universe breakouts are
  single-asset traps unless the whole market ignites together (hence the breadth filter).
- Dip buying with quick recovery exits: captures the base but sells the ramp; dip entries
  with trailing exits bled in chop windows.
- Pure breadth-ramp alone: walk-forward-perfect (worst window 1.0000) but leaves the market's
  early drift uncaptured — 1.0473 on the full window vs the core's 1.0702.
- Coin-flip re-entries after stop-outs: negative expectancy in every declining stress path.

## Risks

The final window may chop harder than any tested path; the core's worst case is bounded by
the brake (about −2.5% plus fill lag) plus whatever the overlay does afterwards, and the
overlay's worst observed case is the driftless-noise path (0.9901). If ETH specifically
crashes while SOL or RAY moon, the core-first priority can miss the first leg; the overlay
only takes over once the core is out.
