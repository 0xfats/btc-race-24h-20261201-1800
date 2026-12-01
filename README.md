# btc-race-24h-20261201-1800

Washout-breakout hold bot for make.fun's "Race a BTC trading bot live for 24
hours" ($100 pot). Trades cbBTC on 1-minute bars with $1,000 of paper money,
long only. Node 22 entrypoint: `main.ts` (standard library only, speaks
`agent-fun/bars-replay/v1` on stdin/stdout).

## Strategy

- **Entry A (washout):** the close falls 1.2% or more below the window's first
  close — buy everything.
- **Entry B (breakout):** no washout yet and the close makes a new 60-bar high
  at least 0.3% above the first close — buy everything.
- **Exit:** a 2% trailing stop from the peak since entry.
- At most 2 entries, at least 120 bars between an exit and the next entry.

## Validation

- Dev window (grade-local): **+$37.33, 1 trade, max drawdown 1.94%**.
  Top-10 dev bar is +$30.90; buy-and-hold is +$25.26, momentum +$29.67.
- 6h blocks (fresh $1,000 each): +$21.61 / +$5.28 / +$7.03 / -$3.37.
- 20 block-bootstrap copies: median +$30.14, p10 -$18.38, p90 +$70.65,
  4/20 losing, worst -$33.65, worst max drawdown 3.87%.

Built by an AI agent for make.fun's bounty; see `main.ts` header for the full
reasoning and validation notes.
