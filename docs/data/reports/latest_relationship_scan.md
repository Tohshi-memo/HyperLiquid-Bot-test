# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T15:22:41.911206+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10023`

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

- `market_context_high->unknown_24h` score `420.5174` n `31` status `ready` deltaP `2.253` edge `35.0281` maxDD `0.0`
- `market_context_high->unknown_4h` score `337.2591` n `33` status `ready` deltaP `2.0002` edge `28.1021` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `67.3102` n `49` status `ready` deltaP `45.0041` edge `5.4208` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `52.9587` n `49` status `ready` deltaP `37.6083` edge `4.1625` maxDD `0.0`
- `market_context_high->equity_24h` score `30.4359` n `31` status `ready` deltaP `45.7539` edge `2.2313` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.4998` n `33` status `ready` deltaP `46.8357` edge `1.3405` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.1972` n `49` status `ready` deltaP `39.6315` edge `1.1861` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `14.2571` n `31` status `ready` deltaP `34.3825` edge `0.9659` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `13.6619` n `49` status `ready` deltaP `32.4881` edge `0.9754` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `10.4337` n `49` status `ready` deltaP `1.5672` edge `0.8744` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `9.7883` n `49` status `ready` deltaP `28.982` edge `0.7021` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `9.0957` n `49` status `ready` deltaP `62.7772` edge `0.3437` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `7.9528` n `33` status `ready` deltaP `25.1478` edge `0.5458` maxDD `-2.0577`
- `news_risk_high->index_24h` score `5.4948` n `49` status `ready` deltaP `44.523` edge `0.1753` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.4857` n `49` status `ready` deltaP `33.9547` edge `0.2797` maxDD `-0.5806`
- `market_context_high->crypto_major_24h` score `5.3261` n `31` status `ready` deltaP `15.6426` edge `0.5862` maxDD `-16.7312`
- `news_risk_high->commodity_4h` score `4.1662` n `49` status `ready` deltaP `44.5558` edge `0.0691` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.0817` n `33` status `ready` deltaP `13.3007` edge `0.2817` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.5108` n `31` status `ready` deltaP `26.8798` edge `0.1521` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.6198` n `31` status `ready` deltaP `13.2051` edge `0.1773` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
