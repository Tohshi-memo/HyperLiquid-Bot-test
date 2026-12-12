# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T11:37:24.813032+00:00`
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

- `market_context_high->unknown_24h` score `859.3631` n `33` status `ready` deltaP `2.0833` edge `71.5997` maxDD `0.0`
- `market_context_high->unknown_4h` score `419.3923` n `33` status `ready` deltaP `3.2197` edge `34.9384` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `69.8075` n `46` status `ready` deltaP `5.1549` edge `5.7983` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.4164` n `46` status `ready` deltaP `48.0903` edge `5.4641` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `49.9215` n `46` status `ready` deltaP `34.5486` edge `3.9298` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2299` n `33` status `ready` deltaP `40.1042` edge `2.0018` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `14.904` n `33` status `ready` deltaP `40.4333` edge `1.0002` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `14.8197` n `46` status `ready` deltaP `33.5825` edge `1.0283` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.1442` n `46` status `ready` deltaP `31.2765` edge `0.7591` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.4493` n `46` status `ready` deltaP `46.4901` edge `0.4431` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3047` n `46` status `ready` deltaP `57.3747` edge `0.3138` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `7.938` n `33` status `ready` deltaP `31.5183` edge `0.4584` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `5.9221` n `46` status `ready` deltaP `25.6694` edge `0.402` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.159` n `46` status `ready` deltaP `53.8043` edge `0.084` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8278` n `46` status `ready` deltaP `38.4511` edge `0.1508` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.3298` n `33` status `ready` deltaP `23.1661` edge `0.2571` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.7204` n `33` status `ready` deltaP `8.9594` edge `0.1972` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.4829` n `46` status `ready` deltaP `31.2765` edge `0.0165` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.4375` n `33` status `ready` deltaP `30.2715` edge `0.0385` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.3866` n `33` status `ready` deltaP `16.3826` edge `0.1284` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
