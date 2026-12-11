# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T05:07:32.889690+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10956`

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

- `market_context_high->unknown_24h` score `494.6321` n `31` status `ready` deltaP `2.9463` edge `41.1997` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `74.5402` n `49` status `ready` deltaP `45.0041` edge `6.0233` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `60.7263` n `49` status `ready` deltaP `37.6083` edge `4.8098` maxDD `0.0`
- `news_risk_high->unknown_1h` score `31.5476` n `49` status `ready` deltaP `2.166` edge `2.6299` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.0067` n `31` status `ready` deltaP `45.7539` edge `2.1122` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.2727` n `31` status `ready` deltaP `53.9634` edge `1.4963` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `22.0247` n `31` status `ready` deltaP `34.3825` edge `1.6132` maxDD `-0.2287`
- `market_context_high->unknown_4h` score `18.9734` n `31` status `ready` deltaP `2.7193` edge `1.5735` maxDD `-0.5073`
- `news_risk_high->equity_24h` score `15.768` n `49` status `ready` deltaP `39.6315` edge `1.067` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1073` n `49` status `ready` deltaP `33.5552` edge `1.0054` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `12.5561` n `31` status `ready` deltaP `15.6426` edge `1.1887` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.617` n `49` status `ready` deltaP `30.5064` edge `0.761` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.0497` n `31` status `ready` deltaP `31.5598` edge `0.6778` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `7.1028` n `49` status `ready` deltaP `55.6715` edge `0.225` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.3153` n `49` status `ready` deltaP `33.9547` edge `0.2655` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.214` n `49` status `ready` deltaP `44.523` edge `0.1519` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.8933` n `31` status `ready` deltaP `16.6119` edge `0.3257` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1048` n `49` status `ready` deltaP `44.4033` edge `0.065` maxDD `-0.183`
- `market_context_high->index_24h` score `3.23` n `31` status `ready` deltaP `26.8798` edge `0.1287` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.7116` n `31` status `ready` deltaP `18.9368` edge `0.1521` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
