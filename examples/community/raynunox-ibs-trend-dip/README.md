# IBS trend-dip — BTCUSDT 4h, long-only spot

Community strategy entry for the Bytex DoraHacks hackathon (community
strategy track). Author: @raynunox (Discord: hailsantaniro).
Simulation/backtest only — not financial advice, no live-trading or
return claim.

## Idea

Internal Bar Strength, `IBS = (close - low) / (high - low)`, measures where a
bar closed inside its own range. A bar that closes near its low (IBS <= 0.20)
inside an established uptrend is a short-term dip, not (yet) a trend break.
Buy the dip only while the trend filter holds; leave quickly when a bar closes
near its high again, when the trend breaks, or when time runs out.

## Market, timeframe, rules

- Market: Binance BTCUSDT spot (`bx-market:v2/BINANCE/BTCUSDT`), 4-hour bars,
  long-only, one position at a time, no leverage.
- Trend filter: `close > EMA(50)` and EMA(50) higher than 10 bars ago
  (expressed in `strategy.json` with `ind.slope`, lookback 10, on EMA(50)).
- Entry signal at bar close: trend filter true and `IBS <= 0.20`.
  Fill at next bar open (no lookahead).
- Exit signal at bar close: `IBS >= 0.80`, or `close < EMA(50)`, or 10 bars
  held (`risk.exit` time stop). Fill at next bar open.
- Protective stop: `entry - 2 x ATR(14)` (`risk.exit`, anchor `entry`,
  ATR offset 2), checked intrabar before close-based exits (conservative
  ordering in the reference simulator).
- Sizing: 25% of cash per position. Cost assumptions in the reference
  simulator: 0.1% fee + 0.05% slippage per side.

## Why 4h bars

On synthetic 1h bars the same rules made 1,105 trades and lost ~54% — the
assumed per-side costs dominate the average 1h range. Aggregating the same
synthetic series to 4h bars (5,000 bars) is the specified timeframe. This is
a cost-structure argument, not a tuned result.

## Evidence so far — synthetic only, NOT an engine backtest

The logic is verified in a Python reference implementation (`reference/`,
8 unit tests, hand-computed expected values) and run on deterministic
synthetic data. **`strategy.json` passes `documents validate`
(valid, 0 warnings, verified 2026-12-22). No Bytex-engine backtest on
real market data has been run yet.** That step is required before this
entry can be submitted; see commands below. Do not quote the synthetic
numbers as market performance.

Synthetic run (regime-switching random walk, seed 20261222, 20,000 synthetic
1h bars aggregated to 5,000 4h bars, start 100,000 simulated units;
reproduce with `python3 reference/backtest_synthetic.py`, output in
`result-synthetic.json`):

- End equity (marked): 101,761.86 (+1.76% on synthetic data)
- Closed trades: 314 (283 signal exits, 31 stops), win rate 60.5%
- Profit factor: 1.04, max drawdown (marked): 9,463.10
- Parameter neighbourhood (same synthetic data): entry_ibs 0.10 -> PF 0.87;
  entry_ibs 0.30 -> PF 1.06; trend 30 -> PF 1.03; trend 80 -> PF 0.95;
  max_hold 5 -> PF 1.01. Mixed neighbours = thin/no demonstrated edge;
  treat as logic verification only.

## Reproduction / verification commands

```bash
# 1. Validate the strategy document (must report: valid, 0 warnings)
dotnet run -c Release --project src/Bytex.Cli -- documents validate \
  --document examples/community/raynunox-ibs-trend-dip/strategy.json

# 2. Build a catalog of Binance BTCUSDT 4h bars (pin the window + checksums)
dotnet run -c Release --project src/Bytex.Cli -- catalog fetch-instruments \
  --path ./catalog --venue BINANCE --quote USDT
#    import 4h klines for bx-market:v2/BINANCE/BTCUSDT into ./catalog,
#    record source archive SHA-256 checksums in this README.

# 3. Engine backtest (record the printed summary verbatim in this README;
#    report it honestly even if it loses money)
dotnet run -c Release --project src/Bytex.Cli -- backtest \
  --config examples/community/raynunox-ibs-trend-dip/backtest.json \
  --output ./reports

# 4. Reference logic tests
python3 -m unittest discover -s examples/community/raynunox-ibs-trend-dip/reference -v
```

## Verification status

- [x] `documents validate` on `strategy.json`: VALID (0 warnings),
  2026-12-22. Only finding: an INFO note that no market-data context was
  supplied, so instrument/series availability was not checked.
- [ ] Engine backtest on real BTCUSDT 4h data: NOT RUN YET. No `result.json`
  is included yet on purpose: it must be the engine's own output, and
  note that `result.json` under `examples/` currently trips
  `ShippedExampleTests` upstream (see issue #2114) — flag that in the PR
  instead of changing engine code.
- [x] Reference implementation + 8 unit tests passing (2026-12-22).
- [x] Synthetic-data run labelled synthetic everywhere it appears.

## AI disclosure

AI tools assisted drafting this strategy document, README, and the reference
implementation. The synthetic numbers above are real output of the included
code on synthetic data. Validation was run for real (valid, 0 warnings)
and recorded above; the engine backtest will be run for real and its
actual output recorded here before submission.
