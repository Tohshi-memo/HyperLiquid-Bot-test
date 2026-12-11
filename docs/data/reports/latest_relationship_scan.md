# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T04:37:29.205188+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10948`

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

- `market_context_high->unknown_24h` score `519.0414` n `31` status `ready` deltaP `3.2929` edge `43.2315` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `74.8906` n `49` status `ready` deltaP `45.0041` edge `6.0525` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `61.0923` n `49` status `ready` deltaP `37.6083` edge `4.8403` maxDD `0.0`
- `market_context_high->equity_24h` score `28.9131` n `31` status `ready` deltaP `45.7539` edge `2.1044` maxDD `0.0`
- `news_risk_high->unknown_1h` score `28.7528` n `49` status `ready` deltaP `2.166` edge `2.397` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `22.3907` n `31` status `ready` deltaP `34.3825` edge `1.6437` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.3087` n `31` status `ready` deltaP `53.9634` edge `1.4993` maxDD `0.0`
- `market_context_high->unknown_4h` score `18.3806` n `31` status `ready` deltaP `2.7193` edge `1.5241` maxDD `-0.5073`
- `news_risk_high->equity_24h` score `15.6744` n `49` status `ready` deltaP `39.6315` edge `1.0592` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1433` n `49` status `ready` deltaP `33.5552` edge `1.0084` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `12.9065` n `31` status `ready` deltaP `15.6426` edge `1.2179` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.6542` n `49` status `ready` deltaP `30.5064` edge `0.7641` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.0869` n `31` status `ready` deltaP `31.5598` edge `0.6809` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.9863` n `49` status `ready` deltaP `55.3249` edge `0.2176` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.3393` n `49` status `ready` deltaP `33.9547` edge `0.2675` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1984` n `49` status `ready` deltaP `44.523` edge `0.1506` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.9437` n `31` status `ready` deltaP `16.9113` edge `0.3279` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1036` n `49` status `ready` deltaP `44.4033` edge `0.0649` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2144` n `31` status `ready` deltaP `26.8798` edge `0.1274` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.7416` n `31` status `ready` deltaP `18.9368` edge `0.1546` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
