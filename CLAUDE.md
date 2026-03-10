# freqtrade (mlsys-io fork)

## Overview
This is the mlsys-io fork of [freqtrade](https://github.com/freqtrade/freqtrade), an open-source cryptocurrency trading bot. This fork is used as the base engine for [PortfolioBench](https://github.com/mlsys-io/PortfolioBench).

## Relationship to PortfolioBench
PortfolioBench vendors this codebase with a single modified file (`freqtrade/exchange/exchange.py`) containing 4 hacks to support non-crypto assets (US stocks, global indices). See PortfolioBench's ANALYSIS.md for full details.

## Key Architecture (for PortfolioBench integration)

### Strategy Interface (`freqtrade/strategy/interface.py`)
- `IStrategy` base class with lifecycle: `populate_indicators()` → `populate_entry_trend()` → `populate_exit_trend()`
- `custom_stake_amount()` for dynamic position sizing
- `adjust_trade_position()` for portfolio rebalancing
- `IntParameter`, `RealParameter`, etc. for hyperopt

### Backtesting Engine (`freqtrade/optimize/backtesting.py`)
- Walk-forward backtesting over historical OHLCV data
- Supports `--pairs`, `--timeframe`, `--timerange` CLI flags
- Exports trades as JSON for analysis

### Data Layer (`freqtrade/data/`)
- Native format: `{PAIR}_QUOTE-{timeframe}.feather`
- DataProvider (`self.dp`) for cross-pair data access in strategies
- `get_pair_dataframe()`, `get_analyzed_dataframe()`, `current_whitelist()`

### Exchange Layer (`freqtrade/exchange/`)
- CCXT-based abstraction for multiple exchanges
- Market validation, fee calculation, leverage tiers
- **PortfolioBench patches this to inject synthetic markets for stock tickers**

## Key Commands
```bash
# Backtesting
freqtrade backtesting --strategy MyStrategy --timeframe 4h --timerange 20250101-20250601 --pairs BTC/USDT ETH/USDT

# Hyperparameter optimization
freqtrade hyperopt --strategy MyStrategy --hyperopt-loss SharpeHyperOptLoss --epochs 100

# Data download
freqtrade download-data --exchange binance --pairs BTC/USDT --timeframes 5m 4h 1d
```
