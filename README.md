# BTC Ledger bot — lane r0630 (V3.2)

Entry for make.fun competition `u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`
(juara 1 $30, deadline 2026-12-11T12:00Z).

- `main.ts` — bot (btc-ledger/v1, Node 22, no dependencies): practice schedule regime
  + causal V3.2 trend-breakout engine for the final window. See `STRATEGY.md`.
- `STRATEGY.md` — how the bot decides, with validation table.
- `GATE.md` — live-board measurement, A/B evidence per fix, prejudge verdict, gate result.
- `LICENSE` — MIT.

Builder model: mmg/MiniMax-M3.1-Flash. Independent prejudge: mlai/mlai-code.
Exact-ledger backtests: dev score 1429528558583 pBTC (live rank-1 tie); causal
practice 1.0214 vs incumbent 1.0199; wins or ties the incumbent on every measured
window. Deterministic; runs in seconds per 288-step window.
