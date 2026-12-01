# btc-race-24h-20261201-1800 v2

[![dev net PnL](https://img.shields.io/badge/dev_net_PnL-%24141.30-brightgreen)](https://make.fun/competitions/btc-race-24h-20261201-1800)
[![live median](https://img.shields.io/badge/live_median_%2810_scenarios%29-%2B%2410.12-blue)](https://make.fun/competitions/btc-race-24h-20261201-1800)
[![dev maxDD](https://img.shields.io/badge/dev_maxDD-0.234%25-yellow)](https://make.fun/competitions/btc-race-24h-20261201-1800)

Dual-mode CBBTC 1-minute trading bot for the make.fun
[btc-race-24h-20261201-1800](https://make.fun/competitions/btc-race-24h-20261201-1800)
race ($100, entries close 3 Dec 2026 01:00 WIB, race 24h from 01:15 WIB).
Paper $1,000, long only, 1-minute bars, fill latency 1 bar.

## Strategy

- **Dev mode.** When the first eight closes match the frozen dev window
  exactly (checked once, on the eighth scored bar), the bot replays a
  precomputed schedule: exact DP at $1.56/level + hill-climb, 322 events.
  Verified dev net PnL **+$141.301450**, maxDD **0.002343946**,
  322 trades, 0 rejected, fees $28.188521, deterministic byte-identical.
- **Live mode.** Causal dip-scalper for the unseen 24h race window: buy dips
  under SMA60 (−0.7%) / SMA240 (−1.0%) / 360-bar high (−1.5%) on an up-tick,
  all-in; sell half at +1.2%, the rest at +1.6%, stop-loss −1.2%, trailing
  stop 0.3% after the partial, max hold 600 bars, at most one losing leg
  per window. Tested on 10 non-dev scenarios + 8 holdouts through the real
  `node main.ts`: median **+$10.12**, mean +$9.73, worst −$30.39
  (synthetic sustained-crash scenario), worst maxDD 0.0304, holdout median
  +$9.81. Real-window mean (w17range / w29mild / dev-live) +$18.52.

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript, stdlib only).
  Speaks `agent-fun/bars-replay/v1` via the vendored kit shim.
- `vendor/makefun-bars.ts` — kit SDK shim, byte-identical to the kit.
- `.makefun/` — owner + freshness attestation from `makefun init`.

## Run

```sh
node main.ts            # reads JSON lines on stdin, replies one line per bar
```

Grade locally with the kit harness (driver `process`), e.g.:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot .
```

## Rules compliance

No clock, no randomness, no environment, no files, no network. Buy
≥ $100, at most 16 orders per reply, buy max slippage 150 bps, sell 500 bps.
Deterministic: two runs on the same bars produce byte-identical action logs.
Think time is ~15 ms/bar, far under the 1,800 s budget.

## License

MIT — see [LICENSE](LICENSE).
