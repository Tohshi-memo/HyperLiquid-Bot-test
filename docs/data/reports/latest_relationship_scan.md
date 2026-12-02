# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T23:52:39.976260+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8114`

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

- `market_context_high->unknown_4h` score `303.642` n `116` status `ready` deltaP `0.7149` edge `25.3054` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6261` n `116` status `ready` deltaP `30.4538` edge `0.1915` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.374` n `116` status `ready` deltaP `11.1295` edge `0.0021` maxDD `-0.2674`
- `market_context_high->equity_24h` score `-0.012` n `116` status `ready` deltaP `7.8844` edge `-0.0339` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.0484` n `116` status `ready` deltaP `9.5984` edge `0.0008` maxDD `-1.3462`
- `market_context_high->crypto_major_4h` score `-0.106` n `116` status `ready` deltaP `12.1846` edge `0.3823` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.2075` n `116` status `ready` deltaP `17.8341` edge `0.0342` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.3231` n `116` status `ready` deltaP `3.3705` edge `0.0033` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6163` n `116` status `ready` deltaP `-2.6946` edge `-0.0049` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6532` n `116` status `ready` deltaP `-4.3413` edge `-0.0036` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9702` n `116` status `ready` deltaP `-6.9688` edge `-0.0152` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2045` n `116` status `ready` deltaP `-3.3244` edge `-0.0392` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3612` n `116` status `ready` deltaP `-3.4483` edge `0.0473` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4635` n `116` status `ready` deltaP `-11.0019` edge `0.0203` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.9715` n `116` status `ready` deltaP `-3.4167` edge `-0.0263` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.0172` n `116` status `ready` deltaP `-12.6472` edge `0.0005` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.6038` n `116` status `ready` deltaP `-8.5846` edge `-0.0211` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8237` n `116` status `ready` deltaP `-14.5658` edge `-0.045` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.76` n `116` status `ready` deltaP `-0.7723` edge `-0.2083` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.2666` n `116` status `ready` deltaP `1.7122` edge `0.3307` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
