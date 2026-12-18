# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T00:52:47.671613+00:00`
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

- `market_context_high->unknown_24h` score `894.633` n `33` status `ready` deltaP `3.4722` edge `74.5296` maxDD `0.0`
- `news_risk_high->unknown_4h` score `886.8702` n `39` status `ready` deltaP `5.8748` edge `73.8739` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `592.1511` n `39` status `ready` deltaP `-4.2201` edge `49.3838` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `234.1131` n `38` status `ready` deltaP `-2.2224` edge `19.5737` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.7729` n `38` status `ready` deltaP `5.1686` edge `17.7158` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `12.327` n `39` status `ready` deltaP `8.1376` edge `0.9901` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `10.4226` n `33` status `ready` deltaP `21.3384` edge `0.7923` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.8368` n `33` status `ready` deltaP `17.8662` edge `0.5289` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.3512` n `33` status `ready` deltaP `19.2235` edge `0.2363` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.0726` n `33` status `ready` deltaP `23.6585` edge `0.1401` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `2.7137` n `33` status `ready` deltaP `31.3763` edge `0.1738` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.5806` n `33` status `ready` deltaP `28.6932` edge `0.0483` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.29` n `38` status `ready` deltaP `25.6303` edge `0.043` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.4867` n `39` status `ready` deltaP `23.4509` edge `0.0605` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.1744` n `38` status `ready` deltaP `14.3555` edge `0.0246` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1205` n `39` status `ready` deltaP `18.1637` edge `0.0069` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.6837` n `38` status `ready` deltaP `9.1142` edge `0.0672` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.6661` n `39` status `ready` deltaP `14.7827` edge `-0.0089` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.2349` n `39` status `ready` deltaP `7.6298` edge `0.0124` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1665` n `39` status `ready` deltaP `7.3277` edge `-0.0018` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
