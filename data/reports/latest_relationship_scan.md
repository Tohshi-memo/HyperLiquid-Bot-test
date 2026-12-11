# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T17:22:32.821406+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10014`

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

- `market_context_high->unknown_24h` score `448.5834` n `31` status `ready` deltaP `2.2569` edge `37.3669` maxDD `0.0`
- `market_context_high->unknown_4h` score `343.9299` n `33` status `ready` deltaP `2.0002` edge `28.658` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `65.4482` n `49` status `ready` deltaP `44.9193` edge `5.2662` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `51.0276` n `49` status `ready` deltaP `37.5` edge `4.0023` maxDD `0.0`
- `market_context_high->equity_24h` score `30.306` n `31` status `ready` deltaP `45.6597` edge `2.2211` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.3006` n `33` status `ready` deltaP `46.8357` edge `1.3239` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.0673` n `49` status `ready` deltaP `39.5373` edge `1.1759` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.4627` n `49` status `ready` deltaP `32.4881` edge `0.9588` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `12.326` n `31` status `ready` deltaP `34.2742` edge `0.8057` maxDD `-0.2287`
- `news_risk_high->unknown_1h` score `11.1477` n `49` status `ready` deltaP `1.4175` edge `0.9349` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `9.5807` n `49` status `ready` deltaP `28.982` edge `0.6848` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `9.2684` n `49` status `ready` deltaP `63.9314` edge `0.3504` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `7.7452` n `33` status `ready` deltaP `25.1478` edge `0.5285` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.647` n `49` status `ready` deltaP `33.8861` edge `0.2936` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4763` n `49` status `ready` deltaP `44.4409` edge `0.1743` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2692` n `49` status `ready` deltaP `45.318` edge `0.0726` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.8875` n `33` status `ready` deltaP `12.4025` edge `0.2715` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4922` n `31` status `ready` deltaP `26.7977` edge `0.1511` maxDD `-0.432`
- `market_context_high->crypto_major_24h` score `3.4641` n `31` status `ready` deltaP `15.5578` edge `0.4316` maxDD `-16.7312`
- `market_context_high->metal_24h` score `2.7925` n `31` status `ready` deltaP `14.3593` edge `0.184` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
