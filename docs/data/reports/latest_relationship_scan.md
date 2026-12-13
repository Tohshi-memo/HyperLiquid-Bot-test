# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T04:37:26.383416+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10032`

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

- `market_context_high->unknown_24h` score `957.603` n `33` status `ready` deltaP `2.2569` edge `79.7852` maxDD `0.0`
- `market_context_high->unknown_4h` score `187.7072` n `52` status `ready` deltaP `4.6318` edge `15.6219` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.6682` n `33` status `ready` deltaP `40.2778` edge `2.1205` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `16.353` n `33` status `ready` deltaP `37.4211` edge `1.1203` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `6.7944` n `33` status `ready` deltaP `14.9306` edge `0.7133` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.1469` n `52` status `ready` deltaP `14.47` edge `0.2165` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9601` n `33` status `ready` deltaP `22.1118` edge `0.138` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.71` n `52` status `ready` deltaP `10.319` edge `0.4852` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.6763` n `33` status `ready` deltaP `32.702` edge `0.0422` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.1674` n `52` status `ready` deltaP `21.0952` edge `0.0606` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.1187` n `52` status `ready` deltaP `27.8729` edge `0.0219` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7942` n `33` status `ready` deltaP `13.1471` edge `0.1894` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.9225` n `52` status `ready` deltaP `8.7402` edge `0.0612` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.3861` n `52` status `ready` deltaP `1.451` edge `0.1077` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.3036` n `52` status `ready` deltaP `14.6015` edge `0.0013` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2338` n `52` status `ready` deltaP `10.0645` edge `0.002` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5819` n `52` status `ready` deltaP `-4.445` edge `0.0016` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.8208` n `52` status `ready` deltaP `-0.7974` edge `0.007` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.2428` n `52` status `ready` deltaP `-3.6938` edge `0.0026` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.862` n `52` status `ready` deltaP `-14.187` edge `-0.0031` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
