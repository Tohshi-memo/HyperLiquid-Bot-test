# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T02:07:27.684467+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8193`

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

- `market_context_high->unknown_4h` score `318.277` n `116` status `ready` deltaP `0.5625` edge `26.526` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6357` n `116` status `ready` deltaP `30.4538` edge `0.1923` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3842` n `116` status `ready` deltaP `11.2792` edge `0.0024` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.1393` n `116` status `ready` deltaP `13.5565` edge `0.4046` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.0218` n `116` status `ready` deltaP `8.2316` edge `-0.0334` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.0445` n `116` status `ready` deltaP `9.5984` edge `0.0013` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.1484` n `116` status `ready` deltaP `18.7022` edge `0.036` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2659` n `116` status `ready` deltaP `3.8913` edge `0.0046` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6069` n `116` status `ready` deltaP `-2.5449` edge `-0.0047` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6812` n `116` status `ready` deltaP `-4.7904` edge `-0.0042` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.974` n `116` status `ready` deltaP `-7.1185` edge `-0.0147` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2606` n `116` status `ready` deltaP `-3.7735` edge `-0.0434` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.362` n `116` status `ready` deltaP `-3.598` edge `0.0482` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4121` n `116` status `ready` deltaP `-10.2397` edge `0.0218` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.8797` n `116` status `ready` deltaP `-2.807` edge `-0.0186` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.9903` n `116` status `ready` deltaP `-12.1899` edge `0.0009` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.5827` n `116` status `ready` deltaP `-8.4349` edge `-0.0194` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.6723` n `116` status `ready` deltaP `-13.4987` edge `-0.0395` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9655` n `116` status `ready` deltaP `-1.4667` edge `-0.2208` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-4.9939` n `116` status `ready` deltaP `3.1011` edge `0.3564` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
