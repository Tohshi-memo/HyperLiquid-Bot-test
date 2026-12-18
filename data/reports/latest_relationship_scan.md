# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T00:37:47.538728+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8981`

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

- `market_context_high->unknown_24h` score `896.1306` n `33` status `ready` deltaP `3.4722` edge `74.6544` maxDD `0.0`
- `news_risk_high->unknown_4h` score `886.8606` n `39` status `ready` deltaP `5.8748` edge `73.8731` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `593.6487` n `39` status `ready` deltaP `-4.2201` edge `49.5086` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `234.1035` n `38` status `ready` deltaP `-2.2224` edge `19.5729` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.8221` n `38` status `ready` deltaP `5.3183` edge `17.7189` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `12.3762` n `39` status `ready` deltaP `8.2873` edge `0.9932` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `10.5114` n `33` status `ready` deltaP `21.3384` edge `0.7997` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.9143` n `33` status `ready` deltaP `18.0398` edge `0.5342` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.392` n `33` status `ready` deltaP `19.2235` edge `0.2397` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.0774` n `33` status `ready` deltaP `23.6585` edge `0.1405` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `2.7431` n `33` status `ready` deltaP `31.5499` edge `0.1764` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.5854` n `33` status `ready` deltaP `28.6932` edge `0.0487` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.3248` n `38` status `ready` deltaP `25.78` edge `0.0449` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.516` n `39` status `ready` deltaP `23.6245` edge `0.0631` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.1756` n `38` status `ready` deltaP `14.3555` edge `0.0247` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1083` n `39` status `ready` deltaP `18.0113` edge `0.0069` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.6939` n `38` status `ready` deltaP `9.2667` edge `0.0675` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.6697` n `39` status `ready` deltaP `14.7827` edge `-0.0086` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.2452` n `39` status `ready` deltaP `7.7823` edge `0.0127` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1774` n `39` status `ready` deltaP `7.4774` edge `-0.0014` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
