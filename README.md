# fin-crypto-lab

Weekly cross-sectional momentum tests on Kraken spot and perpetual futures, using the `fin-equity-lab` honesty battery (DSR, PBO, kill conditions).

**Status:** Complete — **no deployable edge.** 20 sweeps (10 signals × spot/futures): 19 FAIL, 1 narrow PASS (spot `volume_trend`, Sharpe 0.39 = benchmark).

## Quick start

1. Run tests (~0.3s):
   ```bash
   uv run pytest tests/ -v
   ```
2. Download spot data (full trade history, or add `--fast` for max 720 OHLC candles):
   ```bash
   uv run python -m fin_crypto_lab.download --data-dir data/spot
   uv run python -m fin_crypto_lab.download --data-dir data/spot --fast
   ```
3. Download futures data (`futures.kraken.com`):
   ```bash
   uv run python -m fin_crypto_lab.download --futures
   ```
4. Run a sweep:
   ```bash
   uv run python -m fin_crypto_lab.run_sweep --instrument spot
   uv run python -m fin_crypto_lab.run_sweep --instrument futures
   uv run python -m fin_crypto_lab.run_sweep --instrument spot --signal residual
   ```
5. Check exit code: `0` = PASS, `1` = FAIL, `2` = kill condition fired.

## Verdict & trial accounting

- Cumulative honesty battery ran at **N=69** trials.
- The 2026-09-19 batch (60 trials) deflated at N=3 on a panel with a 6-year `XBTUSD` hole; kept as spent trials, not valid results. See `docs/findings/2026-09-23-crypto-verdicts-n3-and-xbt-hole.md`.

## Signals tested

| Signal | Definition |
|---|---|
| `momentum` | Raw price return |
| `residual_momentum` | Removes BTC beta via OLS |
| `volume_weighted_momentum` | Momentum weighted by volume |
| `vol_adjusted_momentum` | Momentum / realized vol |
| `high_proximity` | 52-week high ratio |
| `acceleration` | Recent half vs older half momentum |
| `short_term_reversal` | Negative 28-day return |
| `mean_reversion` | Negative z-score |
| `low_volatility` | Negative realized vol |
| `volume_trend` | Recent vs trailing volume ratio |

## Key invariants

- **Calendar & fills:** 24/7 daily sessions; Sunday 00:00 UTC formation; signal on close, fill on next open.
- **Costs:** Taker fees — 80bp/side (spot), 5bp/side (futures).
- **Pairs:** Kraken altname for spot (`XBTUSD`); currency+USD for futures (`BTCUSD`).
- **Train/test splits:** Spot train 2017-01-01 to 2022-06-30 / test 2022-07-01 to 2026-04-30. Futures train 2022-03-27 to 2024-06-30 / test 2024-07-01 to 2026-09-14.
- **Grid (6 configs):** Top-10/20/30 at lookback 365 (spot) or 90 (futures).

## Architecture & stack

- **Pipeline:** download → panel → signal → backtest → sweep → verdict.
- **APIs:** `api.kraken.com` (spot trades/OHLC) and `futures.kraken.com` (daily candles, full history).
- **Data modules:** `download.py`, `aggregate.py` (trades → daily OHLCV), `store.py` → `data/{spot,futures}/ohlcv/*.parquet` and `manifest.parquet`.
- **Signal modules:** `panel.py` (`[T x N]` numpy matrices), `universe.py` (point-in-time 90d avg daily USD volume), `signals.py` (10 point-in-time functions).
- **Stack:** Python 3.12+, polars, numpy, httpx, pytest, managed with `uv`.
