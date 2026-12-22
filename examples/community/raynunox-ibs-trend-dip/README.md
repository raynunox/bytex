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
  ATR offset 2), checked intrabar (`barExecution: ohlcPath` in
  `backtest.json`).
- Sizing: 25% of cash per position (`percentOfBalance` 25 in
  `strategy.json`). Engine backtest starting balance: 100,000 USDT.
  Fees/slippage are the engine/catalog defaults for the imported Binance
  instrument (total commissions in the run below: 5,019.78076069 USDT);
  the Python reference simulator instead assumes 0.1% fee + 0.05%
  slippage per side.

## Why 4h bars

On synthetic 1h bars the same rules made 1,105 trades and lost ~54% — the
assumed per-side costs dominate the average 1h range. Aggregating the same
synthetic series to 4h bars (5,000 bars) is the specified timeframe. This is
a cost-structure argument, not a tuned result.

## Real-data engine backtest — NEGATIVE result (2025)

`strategy.json` passes `documents validate` (valid, 0 warnings, verified
2026-12-22, also with catalog context). The Bytex engine backtest on real
Binance BTCUSDT 4h data **lost money**: it is reported here exactly as
printed, not cherry-picked or re-tuned after the fact.

Data: Binance public data (data.binance.vision) spot monthly klines,
BTCUSDT 4h, pinned window 2025-01-01T00:00:00Z to 2026-01-01T00:00:00Z
(UTC), 2,190 bars, first bar 2025-01-01T00:00:00Z, last bar
2025-12-31T20:00:00Z, no gaps. Source URLs and SHA-256 checksums
(verified against Binance `.CHECKSUM` files) are in `data-checksums.txt`.
Engine output: `result.json`; full stdout: `backtest-summary.txt`.

Engine summary, verbatim:

```text
Backtest ibs-trend-dip-btcusdt-4h-2025 (bytex)
  Period:     2025-01-01T00:00:00.0000000Z -> 2025-12-31T20:00:00.0000000Z
  Iterations: 2190 in 0.623s
  Orders:     328   Positions: 116 (closed 116, open 0)
  Win rate:   19.8%   Winners 23   Losers 93   Avg duration: 11:22:45.5172413
  [USDT] start 100,000.00  end 76,179.01676311  pnl -23,820.98323689 (-23.82%)  realized -23,820.98323689  unrealized 0.00  fees 5,019.78076069
         max drawdown 23,820.98323689 (23.82%)  sharpe -5.65  sortino -5.40  profit factor 0.06  expectancy -205.35
  [BTC] start 0.00000000  end 0.00000000  pnl 0.00000000 (0.00%)  realized 0.00000000  unrealized 0.00000000  fees 0.00000000
         max drawdown 0.00000000 (0.00%)  sharpe 0.00  sortino 0.00  profit factor 0.00  expectancy 0.00
```

Exact figures from `result.json`: endingBalance 76179.01676311 USDT,
realizedPnl -23820.98323689, returnPct -23.8209832368900,
commissions 5019.78076069, maxDrawdown 23820.98323689
(maxDrawdownPct 23.8209832368900), sharpeRatio -5.647435465731003,
sortinoRatio -5.402088649686135, profitFactor 0.0638644058112044,
expectancy -205.3533037662931, totalOrders 328, totalPositions 116,
closedPositions 116, winners 23, losers 93,
winRate 0.1982758620689655, averageWinner 70.65647465130435,
averageLoser -273.6137866007527, largestWinner 249.15143553,
largestLoser -969.10873335.

Interpretation: on 2025 BTCUSDT 4h data this rule set has no demonstrated
edge — 116 trades, 19.8% win rate, profit factor 0.06, and commissions
alone were 5,019.78 USDT. The synthetic-data result below does not
transfer to real data. Do not trade this as-is.

## Synthetic evidence — logic verification only

The logic is verified in a Python reference implementation (`reference/`,
8 unit tests, hand-computed expected values) and run on deterministic
synthetic data. Do not quote the synthetic numbers as market performance.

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

## Reproduction commands

Run from the repository root (config paths are relative to the repo root).

```bash
# 1. Validate the strategy document (must report: valid, 0 warnings)
dotnet run -c Release --project src/Bytex.Cli -- documents validate \
  --document examples/community/raynunox-ibs-trend-dip/strategy.json

# 2. Fetch Binance USDT instruments into ./catalog
#    (data-api.binance.vision avoids the api.binance.com 451 geo-block
#    seen on GitHub-hosted runners)
dotnet run -c Release --project src/Bytex.Cli -- catalog fetch-instruments \
  --path ./catalog --venue BINANCE --quote USDT \
  --base-url https://data-api.binance.vision

# 3. Download the 12 pinned monthly archives listed in data-checksums.txt
#    from https://data.binance.vision/data/spot/monthly/klines/BTCUSDT/4h/
#    verify each SHA-256, unzip, and normalize to bars.csv with header
#    timestamp,open,high,low,close,volume (ISO-8601 UTC timestamps;
#    2025 archives use microsecond open_time). 2,190 bars expected.

# 4. Import bars into the catalog
dotnet run -c Release --project src/Bytex.Cli -- catalog import-csv \
  --path ./catalog --kind bars \
  --instrument "bx-market:v2/BINANCE/BTCUSDT" \
  --candle-series "bx-candle:v2/BINANCE/BTCUSDT/hour/4/last/provider" \
  --file ./bars.csv

# 5. Engine backtest (writes examples/community/raynunox-ibs-trend-dip/backtest-output/)
dotnet run -c Release --project src/Bytex.Cli -- backtest \
  --config examples/community/raynunox-ibs-trend-dip/backtest.json

# 6. Reference logic tests
python3 -m unittest discover -s examples/community/raynunox-ibs-trend-dip/reference -v
```

## Verification status

- [x] `documents validate` on `strategy.json`: VALID (0 warnings),
  2026-12-22, including with `--catalog ./catalog` context.
- [x] Engine backtest on real BTCUSDT 4h data (2025, 2,190 bars):
  RUN 2026-12-22 — NEGATIVE, -23.82% (see above). `result.json` is the
  engine's own output. Note: `result.json` under `examples/` currently
  trips `ShippedExampleTests` upstream (see issue #2114) — flag that in
  the PR instead of changing engine code.
- [x] Reference implementation + 8 unit tests passing (2026-12-22).
- [x] Synthetic-data run labelled synthetic everywhere it appears.
- [x] Data source + SHA-256 checksums recorded in `data-checksums.txt`.

## AI disclosure

AI tools assisted drafting this strategy document, README, and the reference
implementation. The synthetic numbers above are real output of the included
code on synthetic data. Validation and the real-data engine backtest were
run for real; their actual output (including the negative result) is
recorded above and in `result.json` / `backtest-summary.txt`.
