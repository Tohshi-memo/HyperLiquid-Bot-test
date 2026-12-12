# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T10:36:50.281971+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9985`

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

- `market_context_high->unknown_24h` score `842.7335` n `33` status `ready` deltaP `2.0833` edge `70.2139` maxDD `0.0`
- `market_context_high->unknown_4h` score `409.3435` n `33` status `ready` deltaP `3.2197` edge `34.101` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.27` n `46` status `ready` deltaP `48.0903` edge `5.4519` maxDD `0.0`
- `news_risk_high->unknown_1h` score `60.7068` n `46` status `ready` deltaP `4.7058` edge `5.0429` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.6223` n `46` status `ready` deltaP `33.8542` edge `3.9095` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2059` n `33` status `ready` deltaP `40.1042` edge `1.9998` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `15.1266` n `33` status `ready` deltaP `40.8906` edge `1.0157` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `14.7957` n `46` status `ready` deltaP `33.5825` edge `1.0263` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.3668` n `46` status `ready` deltaP `31.7338` edge `0.7746` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.3374` n `46` status `ready` deltaP `45.7956` edge `0.4384` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.2546` n `46` status `ready` deltaP `56.8539` edge `0.3131` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `7.6388` n `33` status `ready` deltaP `30.8239` edge `0.4381` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.0505` n `46` status `ready` deltaP `25.6694` edge `0.4127` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.2028` n `46` status `ready` deltaP `54.2616` edge `0.0846` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8954` n `46` status `ready` deltaP `39.1455` edge `0.1518` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.4582` n `33` status `ready` deltaP `23.1661` edge `0.2678` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.8487` n `33` status `ready` deltaP `9.5582` edge `0.2039` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.4829` n `46` status `ready` deltaP `31.2765` edge `0.0165` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.4542` n `33` status `ready` deltaP `17.077` edge `0.1294` maxDD `-0.432`
- `market_context_high->fx_24h` score `2.3663` n `33` status `ready` deltaP `29.577` edge `0.0372` maxDD `-0.3081`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
