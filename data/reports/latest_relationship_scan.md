# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T06:37:39.557868+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11562`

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

- `market_context_high->unknown_24h` score `421.0189` n `31` status `ready` deltaP `1.9064` edge `35.0722` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `73.6378` n `49` status `ready` deltaP `45.0041` edge `5.9481` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `59.7759` n `49` status `ready` deltaP `37.6083` edge `4.7306` maxDD `0.0`
- `news_risk_high->unknown_1h` score `32.0312` n `49` status `ready` deltaP `2.166` edge `2.6702` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.3595` n `31` status `ready` deltaP `45.7539` edge `2.1416` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.1851` n `31` status `ready` deltaP `53.9634` edge `1.489` maxDD `0.0`
- `market_context_high->unknown_4h` score `21.9355` n `31` status `ready` deltaP `2.1096` edge `1.8244` maxDD `-0.5073`
- `market_context_high->crypto_alt_24h` score `21.0743` n `31` status `ready` deltaP `34.3825` edge `1.534` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `16.1208` n `49` status `ready` deltaP `39.6315` edge `1.0964` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0197` n `49` status `ready` deltaP `33.5552` edge `0.9981` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `11.6537` n `31` status `ready` deltaP `15.6426` edge `1.1135` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.569` n `49` status `ready` deltaP `30.5064` edge `0.757` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.0017` n `31` status `ready` deltaP `31.5598` edge `0.6738` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `7.4608` n `49` status `ready` deltaP `56.7114` edge `0.2479` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.268` n `49` status `ready` deltaP `44.523` edge `0.1564` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2673` n `49` status `ready` deltaP `33.9547` edge `0.2615` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.118` n `49` status `ready` deltaP `44.4033` edge `0.0661` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.0926` n `33` status `ready` deltaP `13.151` edge `0.2836` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.284` n `31` status `ready` deltaP `26.8798` edge `0.1332` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.6476` n `31` status `ready` deltaP `18.632` edge `0.1488` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
