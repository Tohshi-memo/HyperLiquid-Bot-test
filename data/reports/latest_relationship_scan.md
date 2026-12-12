# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T21:37:34.381917+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9851`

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

- `market_context_high->unknown_24h` score `933.609` n `33` status `ready` deltaP `2.2569` edge `77.7857` maxDD `0.0`
- `market_context_high->unknown_4h` score `161.6214` n `52` status `ready` deltaP `4.4793` edge `13.4491` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.3221` n `33` status `ready` deltaP `40.4514` edge `2.0905` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.6625` n `33` status `ready` deltaP `34.9905` edge `0.9123` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `3.9101` n `33` status `ready` deltaP `14.757` edge `0.4741` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.1597` n `52` status `ready` deltaP `15.0797` edge `0.2135` maxDD `-2.0577`
- `market_context_high->fx_24h` score `3.0771` n `33` status `ready` deltaP `37.2159` edge `0.0455` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.6049` n `33` status `ready` deltaP `18.4659` edge `0.1327` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.3419` n `52` status `ready` deltaP `9.4044` edge `0.4441` maxDD `-10.5245`
- `market_context_high->fx_4h` score `2.1187` n `52` status `ready` deltaP `27.8729` edge `0.0219` maxDD `-0.1598`
- `market_context_high->metal_4h` score `2.0773` n `52` status `ready` deltaP `20.0281` edge `0.0602` maxDD `-0.3158`
- `market_context_high->metal_24h` score `1.6777` n `33` status `ready` deltaP `12.1055` edge `0.1814` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.865` n `52` status `ready` deltaP `8.1414` edge `0.0604` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.3486` n `52` status `ready` deltaP `1.7504` edge `0.1009` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.246` n `52` status `ready` deltaP `13.5536` edge `0.0009` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2113` n `52` status `ready` deltaP `9.6154` edge `0.0021` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5429` n `52` status `ready` deltaP `-3.6965` edge `0.0016` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.7794` n `52` status `ready` deltaP `-0.3401` edge `0.0074` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.3334` n `52` status `ready` deltaP `-4.1511` edge `-0.0019` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8093` n `52` status `ready` deltaP `-13.5882` edge `-0.0027` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
