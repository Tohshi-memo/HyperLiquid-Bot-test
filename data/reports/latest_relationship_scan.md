# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T16:22:30.819380+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10038`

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

- `market_context_high->unknown_24h` score `435.3602` n `31` status `ready` deltaP `2.253` edge `36.265` maxDD `0.0`
- `market_context_high->unknown_4h` score `340.5207` n `33` status `ready` deltaP `2.0002` edge `28.3739` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `66.4186` n `49` status `ready` deltaP `45.0041` edge `5.3465` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `52.0167` n `49` status `ready` deltaP `37.6083` edge `4.084` maxDD `0.0`
- `market_context_high->equity_24h` score `30.4539` n `31` status `ready` deltaP `45.7539` edge `2.2328` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.4446` n `33` status `ready` deltaP `46.8357` edge `1.3359` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.2152` n `49` status `ready` deltaP `39.6315` edge `1.1876` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.6067` n `49` status `ready` deltaP `32.4881` edge `0.9708` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `13.3151` n `31` status `ready` deltaP `34.3825` edge `0.8874` maxDD `-0.2287`
- `news_risk_high->unknown_1h` score `11.1669` n `49` status `ready` deltaP `1.5672` edge `0.9355` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `9.7007` n `49` status `ready` deltaP `28.982` edge `0.6948` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `9.2064` n `49` status `ready` deltaP `63.4705` edge `0.3483` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `7.8652` n `33` status `ready` deltaP `25.1478` edge `0.5385` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.5865` n `49` status `ready` deltaP `33.9547` edge `0.2881` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.496` n `49` status `ready` deltaP `44.523` edge `0.1754` maxDD `-0.1373`
- `market_context_high->crypto_major_24h` score `4.4345` n `31` status `ready` deltaP `15.6426` edge `0.5119` maxDD `-16.7312`
- `news_risk_high->commodity_4h` score `4.2378` n `49` status `ready` deltaP `45.1655` edge `0.071` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.957` n `33` status `ready` deltaP `12.7019` edge `0.2753` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.512` n `31` status `ready` deltaP `26.8798` edge `0.1522` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.7304` n `31` status `ready` deltaP `13.8984` edge `0.1819` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
