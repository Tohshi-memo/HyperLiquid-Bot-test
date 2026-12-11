# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T16:37:31.532826+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10038`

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

- `market_context_high->unknown_24h` score `439.1378` n `31` status `ready` deltaP `2.253` edge `36.5798` maxDD `0.0`
- `market_context_high->unknown_4h` score `340.4943` n `33` status `ready` deltaP `2.0002` edge `28.3717` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `66.1798` n `49` status `ready` deltaP `45.0041` edge `5.3266` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `51.7743` n `49` status `ready` deltaP `37.6083` edge `4.0638` maxDD `0.0`
- `market_context_high->equity_24h` score `30.4227` n `31` status `ready` deltaP `45.7539` edge `2.2302` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.4062` n `33` status `ready` deltaP `46.8357` edge `1.3327` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.184` n `49` status `ready` deltaP `39.6315` edge `1.185` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.5683` n `49` status `ready` deltaP `32.4881` edge `0.9676` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `13.0727` n `31` status `ready` deltaP `34.3825` edge `0.8672` maxDD `-0.2287`
- `news_risk_high->unknown_1h` score `11.1033` n `49` status `ready` deltaP `1.4175` edge `0.9312` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `9.6695` n `49` status `ready` deltaP `28.982` edge `0.6922` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `9.2274` n `49` status `ready` deltaP `63.6438` edge `0.3489` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `7.834` n `33` status `ready` deltaP `25.1478` edge `0.5359` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.6105` n `49` status `ready` deltaP `33.9547` edge `0.2901` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4924` n `49` status `ready` deltaP `44.523` edge `0.1751` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2548` n `49` status `ready` deltaP `45.318` edge `0.0714` maxDD `-0.183`
- `market_context_high->crypto_major_24h` score `4.1957` n `31` status `ready` deltaP `15.6426` edge `0.492` maxDD `-16.7312`
- `market_context_high->crypto_major_1h` score `3.9259` n `33` status `ready` deltaP `12.5522` edge `0.2737` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.5084` n `31` status `ready` deltaP `26.8798` edge `0.1519` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.7515` n `31` status `ready` deltaP `14.0717` edge `0.1825` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
