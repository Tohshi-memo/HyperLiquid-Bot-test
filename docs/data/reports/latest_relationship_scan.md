# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T05:22:34.944699+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10976`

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

- `market_context_high->unknown_24h` score `482.4082` n `31` status `ready` deltaP `2.773` edge `40.1822` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `74.3758` n `49` status `ready` deltaP `45.0041` edge `6.0096` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `60.5583` n `49` status `ready` deltaP `37.6083` edge `4.7958` maxDD `0.0`
- `news_risk_high->unknown_1h` score `31.4876` n `49` status `ready` deltaP `2.166` edge `2.6249` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.0535` n `31` status `ready` deltaP `45.7539` edge `2.1161` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.2523` n `31` status `ready` deltaP `53.9634` edge `1.4946` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `21.8567` n `31` status `ready` deltaP `34.3825` edge `1.5992` maxDD `-0.2287`
- `market_context_high->unknown_4h` score `18.9266` n `31` status `ready` deltaP `2.7193` edge `1.5696` maxDD `-0.5073`
- `news_risk_high->equity_24h` score `15.8148` n `49` status `ready` deltaP `39.6315` edge `1.0709` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0869` n `49` status `ready` deltaP `33.5552` edge `1.0037` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `12.3917` n `31` status `ready` deltaP `15.6426` edge `1.175` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.6026` n `49` status `ready` deltaP `30.5064` edge `0.7598` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.0353` n `31` status `ready` deltaP `31.5598` edge `0.6766` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `7.1635` n `49` status `ready` deltaP `55.8448` edge `0.2289` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.3045` n `49` status `ready` deltaP `33.9547` edge `0.2646` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2212` n `49` status `ready` deltaP `44.523` edge `0.1525` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.8981` n `31` status `ready` deltaP `16.6119` edge `0.3261` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.106` n `49` status `ready` deltaP `44.4033` edge `0.0651` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2372` n `31` status `ready` deltaP `26.8798` edge `0.1293` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.696` n `31` status `ready` deltaP `18.9368` edge `0.1508` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
