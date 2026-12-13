# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T01:22:23.996407+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9875`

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

- `market_context_high->unknown_24h` score `934.7262` n `33` status `ready` deltaP `2.2569` edge `77.8788` maxDD `0.0`
- `market_context_high->unknown_4h` score `185.9946` n `52` status `ready` deltaP `4.4793` edge `15.4802` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.696` n `33` status `ready` deltaP `40.625` edge `2.1205` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `15.2011` n `33` status `ready` deltaP `36.553` edge `1.0301` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `5.6748` n `33` status `ready` deltaP `14.9306` edge `0.62` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.4141` n `52` status `ready` deltaP `15.9944` edge `0.2286` maxDD `-2.0577`
- `market_context_high->fx_24h` score `2.8797` n `33` status `ready` deltaP `34.959` edge `0.0441` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.8322` n `33` status `ready` deltaP `20.7229` edge `0.1366` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.7146` n `52` status `ready` deltaP `10.1665` edge `0.4868` maxDD `-10.5245`
- `market_context_high->metal_4h` score `2.1175` n `52` status `ready` deltaP `20.4854` edge `0.0605` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.0565` n `52` status `ready` deltaP `27.1107` edge `0.0218` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7711` n `33` status `ready` deltaP `12.9735` edge `0.1876` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.8829` n `52` status `ready` deltaP `8.4408` edge `0.0599` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.3486` n `52` status `ready` deltaP `1.7504` edge `0.1009` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2545` n `52` status `ready` deltaP `13.7033` edge `0.001` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2019` n `52` status `ready` deltaP `9.4657` edge `0.0019` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5663` n `52` status `ready` deltaP `-4.1456` edge `0.0016` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.783` n `52` status `ready` deltaP `-0.3401` edge `0.0071` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.181` n `52` status `ready` deltaP `-3.2364` edge `0.0047` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8632` n `52` status `ready` deltaP `-14.187` edge `-0.0032` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
