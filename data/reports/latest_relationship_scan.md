# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T11:07:35.414169+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9973`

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

- `market_context_high->unknown_24h` score `852.9767` n `33` status `ready` deltaP `2.0833` edge `71.0675` maxDD `0.0`
- `market_context_high->unknown_4h` score `415.8163` n `33` status `ready` deltaP `3.2197` edge `34.6404` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.3048` n `46` status `ready` deltaP `48.0903` edge `5.4548` maxDD `0.0`
- `news_risk_high->unknown_1h` score `66.5472` n `46` status `ready` deltaP `4.8555` edge `5.5286` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.7437` n `46` status `ready` deltaP `34.2014` edge `3.9173` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2047` n `33` status `ready` deltaP `40.1042` edge `1.9997` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `15.0026` n `33` status `ready` deltaP `40.5857` edge `1.0074` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `14.7945` n `46` status `ready` deltaP `33.5825` edge `1.0262` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.2428` n `46` status `ready` deltaP `31.4289` edge `0.7663` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.3903` n `46` status `ready` deltaP `46.1428` edge `0.4405` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.2709` n `46` status `ready` deltaP `57.0275` edge `0.3133` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `7.7602` n `33` status `ready` deltaP `31.1711` edge `0.4459` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `5.9893` n `46` status `ready` deltaP `25.6694` edge `0.4076` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1736` n `46` status `ready` deltaP `53.9567` edge `0.0842` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8604` n `46` status `ready` deltaP `38.7983` edge `0.1512` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.397` n `33` status `ready` deltaP `23.1661` edge `0.2627` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.778` n `33` status `ready` deltaP `9.2588` edge `0.2` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.4829` n `46` status `ready` deltaP `31.2765` edge `0.0165` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.4192` n `33` status `ready` deltaP `16.7298` edge `0.1288` maxDD `-0.432`
- `market_context_high->fx_24h` score `2.4025` n `33` status `ready` deltaP `29.9243` edge `0.0379` maxDD `-0.3081`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
