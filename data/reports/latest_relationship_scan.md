# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T21:22:29.132193+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10918`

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

- `market_context_high->unknown_24h` score `858.6078` n `31` status `ready` deltaP `3.2929` edge `71.5287` maxDD `0.0`
- `news_risk_high->unknown_24h` score `181.3182` n `49` status `ready` deltaP `3.2929` edge `15.0879` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.0902` n `49` status `ready` deltaP `45.0041` edge `6.4858` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `66.9579` n `49` status `ready` deltaP `37.6083` edge `5.3291` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8291` n `31` status `ready` deltaP `45.7539` edge `2.0974` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `28.2563` n `31` status `ready` deltaP `34.3825` edge `2.1325` maxDD `-0.2287`
- `market_context_high->unknown_4h` score `26.6836` n `31` status `ready` deltaP `2.8718` edge `2.215` maxDD `-0.5073`
- `market_context_high->crypto_major_4h` score `22.7351` n `31` status `ready` deltaP `54.2683` edge `1.5328` maxDD `0.0`
- `news_risk_high->unknown_1h` score `21.3884` n `49` status `ready` deltaP `2.166` edge `1.7833` maxDD `-0.5632`
- `market_context_high->crypto_major_24h` score `18.1061` n `31` status `ready` deltaP `15.6426` edge `1.6512` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.5904` n `49` status `ready` deltaP `39.6315` edge `1.0522` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5697` n `49` status `ready` deltaP `33.8601` edge `1.0419` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.9002` n `49` status `ready` deltaP `30.5064` edge `0.7846` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.3329` n `31` status `ready` deltaP `31.5598` edge `0.7014` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.9825` n `49` status `ready` deltaP `35.5145` edge `0.3107` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.6273` n `49` status `ready` deltaP `50.4722` edge `0.1367` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1828` n `49` status `ready` deltaP `44.523` edge `0.1493` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.9929` n `31` status `ready` deltaP `16.4622` edge `0.335` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `3.9898` n `49` status `ready` deltaP `43.6411` edge `0.0605` maxDD `-0.183`
- `market_context_high->equity_4h` score `3.2524` n `31` status `ready` deltaP `18.632` edge `0.1992` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
