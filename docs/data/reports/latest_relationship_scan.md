# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T17:52:59.208008+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10829`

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

- `market_context_high->unknown_24h` score `893.4918` n `31` status `ready` deltaP `3.2929` edge `74.4357` maxDD `0.0`
- `news_risk_high->unknown_24h` score `216.2022` n `49` status `ready` deltaP `3.2929` edge `17.9949` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.5666` n `49` status `ready` deltaP `45.0041` edge `6.5255` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.0491` n `49` status `ready` deltaP `38.6482` edge `5.4131` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.3475` n `31` status `ready` deltaP `35.4224` edge `2.2165` maxDD `-0.2287`
- `market_context_high->equity_24h` score `28.9971` n `31` status `ready` deltaP `45.7539` edge `2.1114` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.8793` n `31` status `ready` deltaP `52.5114` edge `1.4732` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.5825` n `31` status `ready` deltaP `15.6426` edge `1.6909` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.7584` n `49` status `ready` deltaP `39.6315` edge `1.0662` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.7139` n `49` status `ready` deltaP `32.1032` edge `0.9823` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.2137` n `49` status `ready` deltaP `28.4502` edge `0.7411` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.6464` n `31` status `ready` deltaP `29.5036` edge `0.6579` maxDD `-2.0577`
- `news_risk_high->unknown_1h` score `8.978` n `49` status `ready` deltaP `1.8516` edge `0.7512` maxDD `-0.5632`
- `news_risk_high->commodity_24h` score `6.4694` n `49` status `ready` deltaP `37.9408` edge `0.3351` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1996` n `49` status `ready` deltaP `44.523` edge `0.1507` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.1939` n `49` status `ready` deltaP `48.2192` edge `0.1156` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8248` n `31` status `ready` deltaP `16.0856` edge `0.3235` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0265` n `49` status `ready` deltaP `44.0096` edge `0.0611` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2156` n `31` status `ready` deltaP `26.8798` edge `0.1275` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.5275` n `31` status `ready` deltaP `16.8753` edge `0.1505` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
