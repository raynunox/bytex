# Donchian Breakout — BTCUSDT 4h (long-only spot)

A trend-following Donchian breakout example for the Bytex community examples.
Author: raynunox. Discord: **hailsantaniro**

## Idea

Donchian breakout systems try to participate in sustained moves rather than predict turning points: buy strength when price closes beyond its recent range, stay in while the trend persists, and leave when price closes back through a shorter opposite range. This is a classic trend-following shape, not a claim of edge. Breakouts frequently fail in range-bound markets, producing repeated small losses (whipsaw); the hope — not a promise — is that occasional large trends compensate.

## Rules (strategy.json, version 2)

Market: Binance BTCUSDT, 4h, spot, long-only.

Entry (all must hold, evaluated on bar close):

- Close above the prior 20-bar high — `level.range` with `lookback: 20`, `excludeCurrent: true`, so the current bar is not part of its own breakout level (compared via `ind.math` subtract + `cond.compare` gt 0).
- Close above EMA50 (`ind.ema`, period 50).
- EMA50 slope over 5 bars greater than 0 (`ind.slope`, percent) — the EMA50 uptrend filter.

Combined with `cond.all`, gated by `risk.maxPositions` (max 1), then `act.order`.

Exit (whichever comes first):

- Close below the prior 10-bar low — `level.range` with `lookback: 10`, `excludeCurrent: true` (`cond.any` into `act.close`).
- Protective stop 2xATR from entry (`risk.exit`, stop anchor `entry`, offset unit `atr`, value `2`). No profit target and no time stop (`timeStopBars: 0`).

Risk / sizing:

- 25% of balance per entry (`act.order`, market buy, `percentOfBalance` value `25`).
- `onlyWhenFlat: true` — no adding to an open position.
- `risk.maxPositions` max 1.

All parameters (20/10 lookbacks, EMA50, 2xATR, 25%) are conventional round numbers fixed **before** the recorded backtest below. They were not tuned after seeing its result, and no threshold was changed in response to it.

## Backtest (backtest.json)

- Instrument / timeframe: BTCUSDT 4h, Binance spot.
- Period: 2025-01-01T00:00:00Z to 2026-01-01T00:00:00Z (the same pinned 2025 dataset used for `raynunox-ibs-trend-dip`).
- Initial balance: 100000 USDT (same as the first community strategy).
- Data: real Binance public monthly spot klines from data.binance.vision (BTCUSDT-4h-2025-01 .. 2025-12), SHA256-verified against pinned checksums in CI, converted to JSONL and imported into the Bytex catalog. No synthetic candles.

### Result

Pending the first CI run of the extended workflow; this section will be updated with the verbatim numbers from `result.json`, whether positive or negative.

## Risk and honest limitations

- This is an educational example, **not financial advice** and not a recommendation to trade it.
- One symbol, one timeframe, one year (2025) is a tiny sample. A good or bad 2025 says little about other years or market regimes; trend systems can underperform for long stretches.
- Past backtest performance does not predict future results. Live fills, fees, slippage, outages and exchange risk differ from this model.
- Long-only spot: it cannot profit from downtrends and sits in cash (or in a losing long until an exit triggers) during them.
- The 2xATR stop can be gapped through in fast moves; a stop is not a guaranteed maximum loss.
- Sizing at 25% of balance with max 1 position limits exposure per trade but does not make the strategy safe; repeated whipsaw losses compound.

## Reproduce

The fork workflow `.github/workflows/cuy-bytex-strategy-validate.yml` downloads the pinned monthly archives, verifies SHA256, converts them to JSONL, imports them into a throwaway catalog, validates, backtests, and commits `result.json`. The core commands are:

```bash
dotnet run --project src/Bytex.Cli -- documents validate examples/community/raynunox-donchian-breakout/strategy.json

dotnet run --project src/Bytex.Cli -- backtest \
  --config examples/community/raynunox-donchian-breakout/backtest.json \
  --catalog "$RUNNER_TEMP/catalog" \
  --json \
  --output examples/community/raynunox-donchian-breakout/result.json
```

## AI disclosure

This strategy, its README and the workflow extension were drafted with AI assistance (Muse) under human direction, then validated and backtested by the Bytex CLI in CI. The recorded result is the CLI output as-is, not hand-edited.
