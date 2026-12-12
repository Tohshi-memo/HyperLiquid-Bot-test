# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T13:07:27.918936+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9845`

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

- `market_context_high->unknown_24h` score `877.5899` n `33` status `ready` deltaP `2.0833` edge `73.1186` maxDD `0.0`
- `market_context_high->unknown_4h` score `433.8451` n `33` status `ready` deltaP `3.2197` edge `36.1428` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `78.5795` n `46` status `ready` deltaP `5.1549` edge `6.5293` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.8748` n `46` status `ready` deltaP `48.0903` edge `5.5023` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.6372` n `46` status `ready` deltaP `35.5903` edge `3.9825` maxDD `0.0`
- `market_context_high->equity_24h` score `27.323` n `33` status `ready` deltaP `40.2778` edge `2.0084` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.9128` n `46` status `ready` deltaP `33.7561` edge `1.0349` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.5141` n `33` status `ready` deltaP `39.5187` edge `0.9738` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `10.7543` n `46` status `ready` deltaP `30.3619` edge `0.7327` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `8.6537` n `33` status `ready` deltaP `32.56` edge `0.5111` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.6034` n `46` status `ready` deltaP `47.5317` edge `0.449` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3759` n `46` status `ready` deltaP `58.0692` edge `0.3151` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `5.7133` n `46` status `ready` deltaP `25.6694` edge `0.3846` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.0715` n `46` status `ready` deltaP `52.8897` edge `0.0828` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.744` n `46` status `ready` deltaP `37.583` edge `0.1496` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.121` n `33` status `ready` deltaP `23.1661` edge `0.2397` maxDD `-2.0577`
- `news_risk_high->fx_4h` score `2.5451` n `46` status `ready` deltaP `32.0387` edge `0.0166` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.5412` n `33` status `ready` deltaP `31.3132` edge `0.0402` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `2.4025` n `33` status `ready` deltaP `8.3606` edge `0.1747` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.3028` n `33` status `ready` deltaP `15.5145` edge `0.1272` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
