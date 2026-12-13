# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T02:52:28.858548+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9874`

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

- `market_context_high->unknown_24h` score `928.9038` n `33` status `ready` deltaP `2.2569` edge `77.3936` maxDD `0.0`
- `market_context_high->unknown_4h` score `186.8898` n `52` status `ready` deltaP `4.4793` edge `15.5548` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.6754` n `33` status `ready` deltaP `40.2778` edge `2.1211` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `15.6854` n `33` status `ready` deltaP `36.7266` edge `1.0693` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `6.252` n `33` status `ready` deltaP `14.9306` edge `0.6681` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.2979` n `52` status `ready` deltaP `15.2322` edge `0.224` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9089` n `33` status `ready` deltaP `21.5909` edge `0.1372` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.8211` n `52` status `ready` deltaP `10.7763` edge `0.4964` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.7844` n `33` status `ready` deltaP `33.9173` edge `0.0431` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.1942` n `52` status `ready` deltaP `21.4001` edge `0.0608` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.0565` n `52` status `ready` deltaP `27.1107` edge `0.0218` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7782` n `33` status `ready` deltaP `12.9735` edge `0.1885` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.9021` n `52` status `ready` deltaP `8.4408` edge `0.0615` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.3986` n `52` status `ready` deltaP `1.7504` edge `0.1073` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2872` n `52` status `ready` deltaP `14.3021` edge `0.0012` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2105` n `52` status `ready` deltaP `9.6154` edge `0.002` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5819` n `52` status `ready` deltaP `-4.445` edge `0.0016` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.7574` n `52` status `ready` deltaP `-0.0352` edge `0.0072` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.1507` n `52` status `ready` deltaP `-2.9316` edge `0.0052` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8872` n `52` status `ready` deltaP `-14.4864` edge `-0.0032` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
