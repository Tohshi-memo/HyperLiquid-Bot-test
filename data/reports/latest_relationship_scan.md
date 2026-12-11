# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T16:07:37.439215+00:00`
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

- `market_context_high->unknown_24h` score `431.6774` n `31` status `ready` deltaP `2.253` edge `35.9581` maxDD `0.0`
- `market_context_high->unknown_4h` score `340.6527` n `33` status `ready` deltaP `2.0002` edge `28.3849` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `66.6574` n `49` status `ready` deltaP `45.0041` edge `5.3664` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `52.2591` n `49` status `ready` deltaP `37.6083` edge `4.1042` maxDD `0.0`
- `market_context_high->equity_24h` score `30.4695` n `31` status `ready` deltaP `45.7539` edge `2.2341` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.4674` n `33` status `ready` deltaP `46.8357` edge `1.3378` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.2308` n `49` status `ready` deltaP `39.6315` edge `1.1889` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.6295` n `49` status `ready` deltaP `32.4881` edge `0.9727` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `13.5575` n `31` status `ready` deltaP `34.3825` edge `0.9076` maxDD `-0.2287`
- `news_risk_high->unknown_1h` score `11.2113` n `49` status `ready` deltaP `1.5672` edge `0.9392` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `9.7235` n `49` status `ready` deltaP `28.982` edge `0.6967` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `9.1841` n `49` status `ready` deltaP `63.2972` edge `0.3476` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `7.888` n `33` status `ready` deltaP `25.1478` edge `0.5404` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.5589` n `49` status `ready` deltaP `33.9547` edge `0.2858` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4984` n `49` status `ready` deltaP `44.523` edge `0.1756` maxDD `-0.1373`
- `market_context_high->crypto_major_24h` score `4.6733` n `31` status `ready` deltaP `15.6426` edge `0.5318` maxDD `-16.7312`
- `news_risk_high->commodity_4h` score `4.222` n `49` status `ready` deltaP `45.0131` edge `0.0707` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.9918` n `33` status `ready` deltaP `12.8516` edge `0.2772` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.5144` n `31` status `ready` deltaP `26.8798` edge `0.1524` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.7082` n `31` status `ready` deltaP `13.7251` edge `0.1812` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
