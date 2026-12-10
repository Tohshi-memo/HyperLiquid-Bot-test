# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T21:07:32.106220+00:00`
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

- `market_context_high->unknown_24h` score `869.0202` n `31` status `ready` deltaP `3.2929` edge `72.3964` maxDD `0.0`
- `news_risk_high->unknown_24h` score `191.7306` n `49` status `ready` deltaP `3.2929` edge `15.9556` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.137` n `49` status `ready` deltaP `45.0041` edge `6.4897` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `67.0287` n `49` status `ready` deltaP `37.6083` edge `5.335` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8087` n `31` status `ready` deltaP `45.7539` edge `2.0957` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `28.3271` n `31` status `ready` deltaP `34.3825` edge `2.1384` maxDD `-0.2287`
- `market_context_high->unknown_4h` score `26.356` n `31` status `ready` deltaP `2.8718` edge `2.1877` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `23.3264` n `49` status `ready` deltaP `2.166` edge `1.9448` maxDD `-0.5632`
- `market_context_high->crypto_major_4h` score `22.6845` n `31` status `ready` deltaP `54.1159` edge `1.5296` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.1529` n `31` status `ready` deltaP `15.6426` edge `1.6551` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.57` n `49` status `ready` deltaP `39.6315` edge `1.0505` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5191` n `49` status `ready` deltaP `33.7077` edge `1.0387` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.8652` n `49` status `ready` deltaP `30.354` edge `0.7827` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.2979` n `31` status `ready` deltaP `31.4074` edge `0.6995` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.0131` n `49` status `ready` deltaP `35.6878` edge `0.3121` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.581` n `49` status `ready` deltaP `50.2989` edge `0.134` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1792` n `49` status `ready` deltaP `44.523` edge `0.149` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.945` n `31` status `ready` deltaP `16.3125` edge `0.332` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `3.9764` n `49` status `ready` deltaP `43.4887` edge `0.0604` maxDD `-0.183`
- `market_context_high->index_24h` score `3.1952` n `31` status `ready` deltaP `26.8798` edge `0.1258` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
