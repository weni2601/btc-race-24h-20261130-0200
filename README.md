# RegimeGrid-24h — BTC scalp race bot (24 hours)

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/weni2601/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/weni2601/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

Entry for the make.fun bounty **"Race a BTC trading bot live for 24 hours"**
(`btc-race-24h-20261130-0200`, $100, 50 places paid).

## Strategy

"RegimeGrid", adapted from the v2 bot that passed the 4-hour race dev gate
(dev net PnL +$1.61, 142 trades, max drawdown 1.4%, 0 rejections).

The 24-hour race differs from the 4-hour race in one way that matters:
the race window needs **≥ 1 trade** (not ≥ 20) and max drawdown ≤ 25%.
The v2 pace-gated dip scalp existed only to buy eligibility under the
20-trade guardrail, so it is deleted here — the core alone makes ~100+
trades per 1,440-bar window.

1. **Regime core:** long when EMA(25) > EMA(75) of the close, flat
   otherwise. The position moves toward its target (100% of equity when
   long, 0 when flat) by one $100 tranche per bar.
2. **Top-tranche grid:** while fully long, the top $100 tranche is sold
   when the close rises 20 bps above the last grid reference and bought
   back when it falls 20 bps below it.

## Verification (24h dev window, 1,440 bars)

Replica-harness results (`python3 -P -s main.py`):

| Metric | Value |
|---|---|
| Dev net PnL | **+$9.82** |
| Trades | 143 |
| Fees | $5.53 |
| Max drawdown | 0.84% |
| Rejections | 0 |
| Determinism | 2 runs byte-identical |

Parameter sweep on the 24h dev window confirmed a wide plateau
(+$9.49 to +$11.21 across EMA(25,75) configs), so the base parameters
(warm-up 40 bars, grid 20 bps, EMA 25/75) are kept — no overfitting to
the argmax.

## Rules compliance

- Python standard library only (`json`, `sys`)
- Long only, max 1 order per reply, all buys exactly $100
- Deterministic: no network, no wall clock, no randomness, no files
  outside the repo
- Self-contained implementation of the `agent-fun/bars-replay/v1`
  protocol (NDJSON stdin/stdout), written from the published JSON
  Schema — no vendored kit shim is copied in

## License

MIT — see `LICENSE`.
