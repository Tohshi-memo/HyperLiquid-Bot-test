# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T08:37:39.352192+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9862`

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

- `market_context_high->unknown_24h` score `385.9329` n `31` status `ready` deltaP `0.8666` edge `32.1553` maxDD `0.0`
- `market_context_high->unknown_4h` score `190.0105` n `32` status `ready` deltaP `2.0579` edge `15.831` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `72.4918` n `49` status `ready` deltaP `45.0041` edge `5.8526` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `58.6047` n `49` status `ready` deltaP `37.6083` edge `4.633` maxDD `0.0`
- `market_context_high->equity_24h` score `29.9043` n `31` status `ready` deltaP `45.7539` edge `2.187` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.0274` n `32` status `ready` deltaP `50.5335` edge `1.4272` maxDD `-0.6115`
- `market_context_high->crypto_alt_24h` score `19.9031` n `31` status `ready` deltaP `34.3825` edge `1.4364` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `16.6656` n `49` status `ready` deltaP `39.6315` edge `1.1418` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.9701` n `49` status `ready` deltaP `33.2503` edge `0.996` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.5774` n `49` status `ready` deltaP `30.5064` edge `0.7577` maxDD `-3.0365`
- `market_context_high->crypto_major_24h` score `10.5077` n `31` status `ready` deltaP `15.6426` edge `1.018` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `9.3657` n `32` status `ready` deltaP `29.0396` edge `0.6376` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `7.9161` n `49` status `ready` deltaP `58.0978` edge `0.2766` maxDD `-0.0059`
- `news_risk_high->unknown_1h` score `6.4568` n `49` status `ready` deltaP `1.8666` edge `0.541` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.352` n `49` status `ready` deltaP `44.523` edge `0.1634` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2121` n `49` status `ready` deltaP `33.9547` edge `0.2569` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1252` n `49` status `ready` deltaP `44.4033` edge `0.0667` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.9715` n `33` status `ready` deltaP `12.5522` edge `0.2775` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.368` n `31` status `ready` deltaP `26.8798` edge `0.1402` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.5101` n `32` status `ready` deltaP `17.378` edge `0.1457` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
