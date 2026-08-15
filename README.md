# BinoDex Quotes & Chart Feed

A data-feed integration module that connects the [Live Market Data & Signal Engine](#) to the BinoDex trading platform.

## What it does

- **Live price feed** — polls BinoDex's instrument list on a short interval to track live prices and payout rates across 250+ trading pairs (crypto, forex, OTC synthetics).
- **Candlestick reconstruction** — turns the incoming price stream into OHLC candles for chart rendering, matching the behavior of BinoDex's own trading terminal.
- **Historical chart data** — retrieves historical candle history for backtesting and signal calibration.
- **Terminal UI** — a lightweight web terminal renders the live candlestick chart using the same feed, for monitoring outside of Telegram.

## Why it's non-trivial

BinoDex, like most modern trading platforms, doesn't offer a simple public data API for its full instrument set — the live feed lives behind the platform's own web application. This module was built by carefully studying how the platform's own terminal sources its data, then reproducing an equivalent, independent feed that can run headlessly and serve other systems (bots, dashboards).

## Stack

Python, REST/WebSocket polling, time-series candle aggregation, lightweight JS charting for the terminal view.

---

*This repository is a public overview only. Implementation details, endpoints, and credentials are not included.*
