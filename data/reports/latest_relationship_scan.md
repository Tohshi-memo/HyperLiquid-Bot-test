# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T06:07:31.446110+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11530`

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

- `market_context_high->unknown_24h` score `445.6406` n `31` status `ready` deltaP `2.253` edge `37.1217` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `73.9414` n `49` status `ready` deltaP `45.0041` edge `5.9734` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `60.0927` n `49` status `ready` deltaP `37.6083` edge `4.757` maxDD `0.0`
- `news_risk_high->unknown_1h` score `30.6212` n `49` status `ready` deltaP `2.166` edge `2.5527` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.2299` n `31` status `ready` deltaP `45.7539` edge `2.1308` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.2175` n `31` status `ready` deltaP `53.9634` edge `1.4917` maxDD `0.0`
- `market_context_high->unknown_4h` score `22.0451` n `31` status `ready` deltaP `2.4144` edge `1.8315` maxDD `-0.5073`
- `market_context_high->crypto_alt_24h` score `21.3911` n `31` status `ready` deltaP `34.3825` edge `1.5604` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `15.9912` n `49` status `ready` deltaP `39.6315` edge `1.0856` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0521` n `49` status `ready` deltaP `33.5552` edge `1.0008` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `11.9573` n `31` status `ready` deltaP `15.6426` edge `1.1388` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.5846` n `49` status `ready` deltaP `30.5064` edge `0.7583` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.0173` n `31` status `ready` deltaP `31.5598` edge `0.6751` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `7.3383` n `49` status `ready` deltaP `56.3647` edge `0.24` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.2841` n `49` status `ready` deltaP `33.9547` edge `0.2629` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2476` n `49` status `ready` deltaP `44.523` edge `0.1547` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.1168` n `49` status `ready` deltaP `44.4033` edge `0.066` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.0554` n `33` status `ready` deltaP `12.8516` edge `0.2825` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.2636` n `31` status `ready` deltaP `26.8798` edge `0.1315` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.6488` n `31` status `ready` deltaP `18.632` edge `0.1489` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
