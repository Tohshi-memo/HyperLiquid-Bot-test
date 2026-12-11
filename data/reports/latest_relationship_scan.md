# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T00:52:23.940879+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10912`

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

- `market_context_high->unknown_24h` score `697.9674` n `31` status `ready` deltaP `3.2929` edge `58.142` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `78.1966` n `49` status `ready` deltaP `45.0041` edge `6.328` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `64.6155` n `49` status `ready` deltaP `37.6083` edge `5.1339` maxDD `0.0`
- `market_context_high->equity_24h` score `28.9599` n `31` status `ready` deltaP `45.7539` edge `2.1083` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `25.9139` n `31` status `ready` deltaP `34.3825` edge `1.9373` maxDD `-0.2287`
- `market_context_high->unknown_4h` score `25.8184` n `31` status `ready` deltaP `2.8718` edge `2.1429` maxDD `-0.5073`
- `market_context_high->crypto_major_4h` score `22.7497` n `31` status `ready` deltaP `54.4207` edge `1.533` maxDD `0.0`
- `news_risk_high->unknown_24h` score `20.6778` n `49` status `ready` deltaP `3.2929` edge `1.7012` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `16.2125` n `31` status `ready` deltaP `15.6426` edge `1.4934` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.7212` n `49` status `ready` deltaP `39.6315` edge `1.0631` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5843` n `49` status `ready` deltaP `34.0125` edge `1.0421` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `13.6676` n `49` status `ready` deltaP `2.0163` edge `1.1409` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `10.8848` n `49` status `ready` deltaP `30.6589` edge `0.7823` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.3175` n `31` status `ready` deltaP `31.7123` edge `0.6991` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.299` n `49` status `ready` deltaP `52.8985` edge `0.1765` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.6485` n `49` status `ready` deltaP `34.4746` edge `0.2898` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.19` n `49` status `ready` deltaP `44.523` edge `0.1499` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.1656` n `31` status `ready` deltaP `17.5101` edge `0.3424` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0832` n `49` status `ready` deltaP `44.4033` edge `0.0632` maxDD `-0.183`
- `market_context_high->equity_4h` score `3.3542` n `31` status `ready` deltaP `19.3941` edge `0.2026` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
