# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T00:07:26.806799+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8234`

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

- `market_context_high->unknown_4h` score `303.528` n `116` status `ready` deltaP `0.7149` edge `25.2959` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6261` n `116` status `ready` deltaP `30.4538` edge `0.1915` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.374` n `116` status `ready` deltaP `11.1295` edge `0.0021` maxDD `-0.2674`
- `market_context_high->equity_24h` score `0.0223` n `116` status `ready` deltaP `8.058` edge `-0.0322` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.0492` n `116` status `ready` deltaP `9.5984` edge `0.0007` maxDD `-1.3462`
- `market_context_high->crypto_major_4h` score `-0.0668` n `116` status `ready` deltaP `12.337` edge `0.3863` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.1977` n `116` status `ready` deltaP `18.0077` edge `0.0343` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.3044` n `116` status `ready` deltaP `3.5441` edge `0.0037` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6163` n `116` status `ready` deltaP `-2.6946` edge `-0.0049` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6439` n `116` status `ready` deltaP `-4.1916` edge `-0.0034` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9694` n `116` status `ready` deltaP `-6.9688` edge `-0.0151` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.1819` n `116` status `ready` deltaP `-3.1747` edge `-0.0373` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3433` n `116` status `ready` deltaP `-3.2986` edge `0.0486` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4532` n `116` status `ready` deltaP `-10.8495` edge `0.0206` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.9355` n `116` status `ready` deltaP `-3.2643` edge `-0.0227` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.0069` n `116` status `ready` deltaP `-12.4947` edge `0.0008` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.5796` n `116` status `ready` deltaP `-8.4349` edge `-0.019` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8031` n `116` status `ready` deltaP `-14.4134` edge `-0.0443` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.7895` n `116` status `ready` deltaP `-0.9459` edge `-0.2096` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.2272` n `116` status `ready` deltaP `1.8858` edge `0.3346` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
