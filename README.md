# BinoDex Quotes & Chart Feed

*Русская версия ниже ⬇️*

A data-feed integration module that connects the [Live Market Data & Signal Engine](https://github.com/1marson/market-signal-engine) to the **BinoDex** trading platform.

## What it does

- **Live price feed** — polls BinoDex's instrument list on a short interval to track live prices and payout rates across 250+ trading pairs (crypto, forex, OTC synthetics).
- **Candlestick reconstruction** — turns the incoming price stream into OHLC candles for chart rendering, matching the behavior of BinoDex's own trading terminal.
- **Historical chart data** — retrieves historical candle history for backtesting and signal calibration.
- **Terminal UI** — a lightweight web terminal renders the live candlestick chart using the same feed, for monitoring outside of Telegram.

## Why it's non-trivial

BinoDex, like most modern trading platforms, doesn't offer a simple public data API for its full instrument set — the live feed lives behind the platform's own web application. This module was built by carefully studying how the platform's own terminal sources its data, then reproducing an equivalent, independent feed that can run headlessly and serve other systems (bots, dashboards).

## Project structure

*(simplified overview)*

```
binodex-quotes-feed/
├── bridge/            # keeps a live session with the platform and pulls the raw price stream
│   └── poller          # short-interval polling loop over the instrument list
├── candles/           # turns the raw price stream into OHLC candles per timeframe
├── auth/              # keeps the trading-platform session alive / refreshes it when needed
├── terminal/          # lightweight web UI for live chart monitoring
│   ├── index.html
│   ├── terminal.html
│   └── charting library
├── storage/           # local tick/candle history for backtesting and calibration
└── README.md
```

## How it works — illustrative example

*(Simplified example for demonstration only — not the production source.)*

```python
import time

def poll_prices(get_instrument_list, on_price_update, interval_sec=1.5):
    """Continuously polls the instrument list and forwards fresh prices downstream."""
    last_prices = {}
    while True:
        for instrument in get_instrument_list():
            symbol, price = instrument["symbol"], instrument["last_price"]
            if last_prices.get(symbol) != price:
                on_price_update(symbol, price, time.time())
                last_prices[symbol] = price
        time.sleep(interval_sec)
```

**Example candle shape served to the terminal:**

```json
{
  "symbol": "BTC-OTC",
  "interval": "1m",
  "candles": [
    { "t": 1755000000000, "o": 51799.8, "h": 51812.4, "l": 51775.1, "c": 51796.1 },
    { "t": 1755000060000, "o": 51796.1, "h": 51805.0, "l": 51788.6, "c": 51792.7 }
  ]
}
```

## Stack

Python, REST/WebSocket polling, time-series candle aggregation, lightweight JS charting for the terminal view.

---
---

# BinoDex — поток котировок и графика

Модуль интеграции с платформой **BinoDex**, подключающий [движок рыночных данных и сигналов](https://github.com/1marson/market-signal-engine) к этой платформе.

## Что делает

- **Поток живых цен** — опрашивает список инструментов BinoDex с коротким интервалом, отслеживая цены и выплаты по 250+ торговым парам (крипта, форекс, OTC-синтетика).
- **Сборка свечей** — превращает входящий поток цен в OHLC-свечи для графика, повторяя поведение собственного терминала BinoDex.
- **Исторические данные** — забирает историю свечей для бэктестинга и калибровки сигналов.
- **UI терминала** — лёгкий веб-терминал рисует живой свечной график на том же потоке данных, для мониторинга вне Telegram.

## Почему это нетривиально

BinoDex, как и большинство современных торговых платформ, не даёт простого публичного API на весь набор инструментов — живой поток данных живёт внутри их собственного веб-приложения. Модуль построен на тщательном изучении того, как терминал платформы сам получает данные, с последующим воспроизведением эквивалентного независимого потока, который может работать headless и обслуживать другие системы (ботов, дашборды).

## Структура проекта

*(упрощённый обзор)*

```
binodex-quotes-feed/
├── bridge/            # держит живую сессию с платформой и забирает сырой поток цен
│   └── poller          # цикл опроса списка инструментов с коротким интервалом
├── candles/           # превращает сырой поток цен в OHLC-свечи по таймфреймам
├── auth/              # поддерживает/обновляет сессию на торговой платформе
├── terminal/          # лёгкий веб-UI для мониторинга живого графика
│   ├── index.html
│   ├── terminal.html
│   └── библиотека графиков
├── storage/           # локальная история тиков/свечей для бэктестинга и калибровки
└── README.md
```

## Как это работает — пример

*(Упрощённый пример для демонстрации, не боевой исходный код.)*

```python
import time

def poll_prices(get_instrument_list, on_price_update, interval_sec=1.5):
    """Непрерывно опрашивает список инструментов и передаёт свежие цены дальше."""
    last_prices = {}
    while True:
        for instrument in get_instrument_list():
            symbol, price = instrument["symbol"], instrument["last_price"]
            if last_prices.get(symbol) != price:
                on_price_update(symbol, price, time.time())
                last_prices[symbol] = price
        time.sleep(interval_sec)
```

**Пример формата свечей, который отдаётся терминалу:**

```json
{
  "symbol": "BTC-OTC",
  "interval": "1m",
  "candles": [
    { "t": 1755000000000, "o": 51799.8, "h": 51812.4, "l": 51775.1, "c": 51796.1 },
    { "t": 1755000060000, "o": 51796.1, "h": 51805.0, "l": 51788.6, "c": 51792.7 }
  ]
}
```

## Стек

Python, опрос REST/WebSocket, агрегация временных рядов в свечи, лёгкая JS-библиотека графиков для терминала.

---

*This repository is a public overview with illustrative examples only. Real endpoints, credentials, and production source are not included. / Этот репозиторий — публичное описание с иллюстративными примерами. Реальные эндпоинты, учётные данные и боевой код не включены.*
