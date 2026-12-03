# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T12:22:26.981090+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7376`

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

- `market_context_high->unknown_4h` score `271.5377` n `116` status `ready` deltaP `1.1722` edge `22.627` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.7296` n `116` status `ready` deltaP `37.5719` edge `0.236` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `1.2585` n `116` status `ready` deltaP `14.3187` edge `0.543` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.9338` n `116` status `ready` deltaP `8.2316` edge `0.0426` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.4667` n `116` status `ready` deltaP `12.7762` edge `0.003` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.169` n `116` status `ready` deltaP `13.1045` edge `0.0053` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1375` n `116` status `ready` deltaP `22.1744` edge `0.0495` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.1596` n `116` status `ready` deltaP `4.0649` edge `0.0123` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4629` n `116` status `ready` deltaP `-0.1497` edge `-0.0022` maxDD `-1.1581`
- `market_context_high->crypto_major_24h` score `-0.5545` n `116` status `ready` deltaP `10.2191` edge `0.8781` maxDD `-63.3858`
- `market_context_high->index_1h` score `-0.6306` n `116` status `ready` deltaP `-3.8922` edge `-0.0037` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8989` n `116` status `ready` deltaP `-1.5022` edge `0.0936` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0013` n `116` status `ready` deltaP `-7.1185` edge `-0.0182` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.1626` n `116` status `ready` deltaP `-6.5812` edge `0.0294` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.178` n `116` status `ready` deltaP `-2.8753` edge `-0.0388` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.0289` n `116` status `ready` deltaP `-12.6472` edge `-0.001` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0651` n `116` status `ready` deltaP `-3.4167` edge `-0.0383` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.309` n `116` status `ready` deltaP `-7.6864` edge `0.0107` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0756` n `116` status `ready` deltaP `-16.3951` edge `-0.0538` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9547` n `116` status `ready` deltaP `-1.4667` edge `-0.2199` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
