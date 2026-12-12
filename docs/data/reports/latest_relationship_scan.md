# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T23:22:24.428558+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9862`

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

- `market_context_high->unknown_24h` score `940.2498` n `33` status `ready` deltaP `2.2569` edge `78.3391` maxDD `0.0`
- `market_context_high->unknown_4h` score `185.7786` n `52` status `ready` deltaP `4.4793` edge `15.4622` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.492` n `33` status `ready` deltaP `40.625` edge `2.1035` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.3529` n `33` status `ready` deltaP `35.685` edge `0.9652` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `4.6133` n `33` status `ready` deltaP `14.757` edge `0.5327` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.2539` n `52` status `ready` deltaP `15.537` edge `0.2183` maxDD `-2.0577`
- `market_context_high->fx_24h` score `3.0016` n `33` status `ready` deltaP `36.3479` edge `0.045` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.6887` n `33` status `ready` deltaP `19.334` edge `0.1339` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.3997` n `52` status `ready` deltaP `9.5568` edge `0.4505` maxDD `-10.5245`
- `market_context_high->fx_4h` score `2.0675` n `52` status `ready` deltaP `27.2631` edge `0.0217` maxDD `-0.1598`
- `market_context_high->metal_4h` score `2.0139` n `52` status `ready` deltaP `19.2659` edge `0.06` maxDD `-0.3158`
- `market_context_high->metal_24h` score `1.6976` n `33` status `ready` deltaP `12.2791` edge `0.1828` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.8374` n `52` status `ready` deltaP `8.1414` edge `0.0581` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.2504` n `52` status `ready` deltaP `1.1516` edge `0.0923` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2304` n `52` status `ready` deltaP `13.2542` edge `0.0009` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2027` n `52` status `ready` deltaP `9.4657` edge `0.002` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5834` n `52` status `ready` deltaP `-4.445` edge `0.0014` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.8512` n `52` status `ready` deltaP `-1.1023` edge `0.0065` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.3554` n `52` status `ready` deltaP `-4.456` edge `-0.0017` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8501` n `52` status `ready` deltaP `-14.0373` edge `-0.0031` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
