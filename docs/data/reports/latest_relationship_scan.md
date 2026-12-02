# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T06:37:24.684692+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8266`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `market_context_high->unknown_4h` score `193.044` n `116` status `ready` deltaP `0.7149` edge `16.0889` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.9342` n `116` status `ready` deltaP `29.7594` edge `0.2218` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3141` n `116` status `ready` deltaP `10.0816` edge `0.0014` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1694` n `116` status `ready` deltaP `7.6167` edge `-0.0015` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3552` n `116` status `ready` deltaP `15.9244` edge `0.028` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6299` n `116` status `ready` deltaP `-3.7425` edge `-0.0046` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7238` n `116` status `ready` deltaP `-4.0419` edge `-0.0097` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9164` n `116` status `ready` deltaP `-5.9209` edge `-0.0153` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.0869` n `116` status `ready` deltaP `8.8309` edge `0.2789` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.216` n `116` status `ready` deltaP `-2.7059` edge `-0.0306` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2638` n `116` status `ready` deltaP `-2.8753` edge `-0.0498` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6177` n `116` status `ready` deltaP `-4.6459` edge `0.0224` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7538` n `116` status `ready` deltaP `-14.0507` edge `0.0034` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0878` n `116` status `ready` deltaP `-13.1045` edge `-0.0055` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.443` n `116` status `ready` deltaP `-3.874` edge `-0.0837` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.5548` n `116` status `ready` deltaP `-11.6695` edge `-0.0419` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7099` n `116` status `ready` deltaP `-7.9858` edge `-0.0387` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.4423` n `116` status `ready` deltaP `-4.5917` edge `-0.2397` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-5.5693` n `116` status `ready` deltaP `0.5927` edge `-0.4484` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.6689` n `116` status `ready` deltaP `-4.0054` edge `-0.0317` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
