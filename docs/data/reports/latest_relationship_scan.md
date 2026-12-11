# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T17:37:25.049732+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10014`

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

- `market_context_high->unknown_24h` score `452.3394` n `31` status `ready` deltaP `2.2569` edge `37.6799` maxDD `0.0`
- `market_context_high->unknown_4h` score `344.1099` n `33` status `ready` deltaP `2.0002` edge `28.673` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `65.2538` n `49` status `ready` deltaP `44.9193` edge `5.25` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `50.82` n `49` status `ready` deltaP `37.5` edge `3.985` maxDD `0.0`
- `market_context_high->equity_24h` score `30.2772` n `31` status `ready` deltaP `45.6597` edge `2.2187` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.2742` n `33` status `ready` deltaP `46.8357` edge `1.3217` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.0385` n `49` status `ready` deltaP `39.5373` edge `1.1735` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.4363` n `49` status `ready` deltaP `32.4881` edge `0.9566` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `12.1184` n `31` status `ready` deltaP `34.2742` edge `0.7884` maxDD `-0.2287`
- `news_risk_high->unknown_1h` score `11.2545` n `49` status `ready` deltaP `1.4175` edge `0.9438` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `9.5397` n `49` status `ready` deltaP `28.8296` edge `0.6824` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `9.2732` n `49` status `ready` deltaP `63.9314` edge `0.3508` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `7.7042` n `33` status `ready` deltaP `24.9954` edge `0.5261` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.671` n `49` status `ready` deltaP `33.8861` edge `0.2956` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4727` n `49` status `ready` deltaP `44.4409` edge `0.174` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2862` n `49` status `ready` deltaP `45.4704` edge `0.073` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.8599` n `33` status `ready` deltaP `12.2528` edge `0.2702` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4886` n `31` status `ready` deltaP `26.7977` edge `0.1508` maxDD `-0.432`
- `market_context_high->crypto_major_24h` score `3.2697` n `31` status `ready` deltaP `15.5578` edge `0.4154` maxDD `-16.7312`
- `market_context_high->metal_24h` score `2.7973` n `31` status `ready` deltaP `14.3593` edge `0.1844` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
