# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T09:07:39.222917+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9815`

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

- `market_context_high->unknown_24h` score `386.2581` n `31` status `ready` deltaP `0.8666` edge `32.1824` maxDD `0.0`
- `market_context_high->unknown_4h` score `356.3225` n `33` status `ready` deltaP `2.1526` edge `29.6897` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `72.2146` n `49` status `ready` deltaP `45.0041` edge `5.8295` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `58.3263` n `49` status `ready` deltaP `37.6083` edge `4.6098` maxDD `0.0`
- `market_context_high->equity_24h` score `30.0279` n `31` status `ready` deltaP `45.7539` edge `2.1973` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.908` n `33` status `ready` deltaP `47.9028` edge `1.3674` maxDD `-1.5535`
- `market_context_high->crypto_alt_24h` score `19.6247` n `31` status `ready` deltaP `34.3825` edge `1.4132` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `16.7892` n `49` status `ready` deltaP `39.6315` edge `1.1521` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0701` n `49` status `ready` deltaP `33.5552` edge `1.0023` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.6678` n `49` status `ready` deltaP `30.8113` edge `0.7632` maxDD `-3.0365`
- `market_context_high->crypto_major_24h` score `10.2305` n `31` status `ready` deltaP `15.6426` edge `0.9949` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `8.8323` n `33` status `ready` deltaP `26.9771` edge `0.6069` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `8.0147` n `49` status `ready` deltaP `58.4445` edge `0.2825` maxDD `-0.0059`
- `news_risk_high->unknown_1h` score `6.6188` n `49` status `ready` deltaP `1.8666` edge `0.5545` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.3712` n `49` status `ready` deltaP `44.523` edge `0.165` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2013` n `49` status `ready` deltaP `33.9547` edge `0.256` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1228` n `49` status `ready` deltaP `44.4033` edge `0.0665` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.9475` n `33` status `ready` deltaP `12.4025` edge `0.2765` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.3872` n `31` status `ready` deltaP `26.8798` edge `0.1418` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4659` n `49` status `ready` deltaP `30.9887` edge `0.017` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
