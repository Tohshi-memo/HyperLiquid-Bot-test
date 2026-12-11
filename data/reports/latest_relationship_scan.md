# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T07:52:25.132948+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10265`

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

- `market_context_high->unknown_24h` score `391.7848` n `31` status `ready` deltaP `1.0399` edge `32.6418` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `72.9106` n `49` status `ready` deltaP `45.0041` edge `5.8875` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `59.0187` n `49` status `ready` deltaP `37.6083` edge `4.6675` maxDD `0.0`
- `news_risk_high->unknown_1h` score `31.0124` n `49` status `ready` deltaP `1.8666` edge `2.5873` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.6883` n `31` status `ready` deltaP `45.7539` edge `2.169` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.1031` n `31` status `ready` deltaP `53.6585` edge `1.4842` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `20.3171` n `31` status `ready` deltaP `34.3825` edge `1.4709` maxDD `-0.2287`
- `market_context_high->unknown_4h` score `17.8985` n `31` status `ready` deltaP `1.9571` edge `1.489` maxDD `-0.5073`
- `news_risk_high->equity_24h` score `16.4496` n `49` status `ready` deltaP `39.6315` edge `1.1238` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.9377` n `49` status `ready` deltaP `33.2503` edge `0.9933` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `10.9265` n `31` status `ready` deltaP `15.6426` edge `1.0529` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.5292` n `49` status `ready` deltaP `30.354` edge `0.7547` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9619` n `31` status `ready` deltaP `31.4074` edge `0.6715` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `7.7557` n `49` status `ready` deltaP `57.5779` edge `0.2667` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.3196` n `49` status `ready` deltaP `44.523` edge `0.1607` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2265` n `49` status `ready` deltaP `33.9547` edge `0.2581` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1204` n `49` status `ready` deltaP `44.4033` edge `0.0663` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.0086` n `33` status `ready` deltaP `12.7019` edge `0.2796` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.3356` n `31` status `ready` deltaP `26.8798` edge `0.1375` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.708` n `31` status `ready` deltaP `18.9368` edge `0.1518` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
