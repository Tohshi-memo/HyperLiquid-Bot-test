# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T03:52:32.691273+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10030`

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

- `market_context_high->unknown_24h` score `945.0366` n `33` status `ready` deltaP `2.2569` edge `78.738` maxDD `0.0`
- `market_context_high->unknown_4h` score `187.2126` n `52` status `ready` deltaP `4.4793` edge `15.5817` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.6838` n `33` status `ready` deltaP `40.2778` edge `2.1218` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `16.0461` n `33` status `ready` deltaP `36.9003` edge `1.0982` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `6.5856` n `33` status `ready` deltaP `14.9306` edge `0.6959` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.1675` n `52` status `ready` deltaP `14.6224` edge `0.2172` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9577` n `33` status `ready` deltaP `22.1118` edge `0.1378` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.746` n `52` status `ready` deltaP `10.4714` edge `0.4888` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.7228` n `33` status `ready` deltaP `33.2229` edge `0.0426` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.1686` n `52` status `ready` deltaP `21.0952` edge `0.0607` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.0821` n `52` status `ready` deltaP `27.4155` edge `0.0219` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7828` n `33` status `ready` deltaP `12.9735` edge `0.1891` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.9345` n `52` status `ready` deltaP `8.7402` edge `0.0622` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.4048` n `52` status `ready` deltaP `1.6007` edge `0.1091` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2958` n `52` status `ready` deltaP `14.4518` edge `0.0013` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2261` n `52` status `ready` deltaP `9.9148` edge `0.002` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5896` n `52` status `ready` deltaP `-4.5947` edge `0.0016` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.783` n `52` status `ready` deltaP `-0.3401` edge `0.0071` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.1942` n `52` status `ready` deltaP `-3.2364` edge `0.0036` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8501` n `52` status `ready` deltaP `-14.0373` edge `-0.0031` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
