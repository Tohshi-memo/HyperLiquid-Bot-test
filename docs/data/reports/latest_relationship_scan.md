# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T08:52:36.880170+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9492`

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

- `market_context_high->unknown_24h` score `386.1069` n `31` status `ready` deltaP `0.8666` edge `32.1698` maxDD `0.0`
- `market_context_high->unknown_4h` score `179.3593` n `32` status `ready` deltaP `2.0579` edge `14.9434` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `72.3574` n `49` status `ready` deltaP `45.0041` edge `5.8414` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `58.4691` n `49` status `ready` deltaP `37.6083` edge `4.6217` maxDD `0.0`
- `market_context_high->equity_24h` score `29.9667` n `31` status `ready` deltaP `45.7539` edge `2.1922` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.0804` n `32` status `ready` deltaP `50.686` edge `1.4306` maxDD `-0.6115`
- `market_context_high->crypto_alt_24h` score `19.7675` n `31` status `ready` deltaP `34.3825` edge `1.4251` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `16.728` n `49` status `ready` deltaP `39.6315` edge `1.147` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0231` n `49` status `ready` deltaP `33.4028` edge `0.9994` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.6244` n `49` status `ready` deltaP `30.6589` edge `0.7606` maxDD `-3.0365`
- `market_context_high->crypto_major_24h` score `10.3733` n `31` status `ready` deltaP `15.6426` edge `1.0068` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `9.4127` n `32` status `ready` deltaP `29.1921` edge `0.6405` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `7.966` n `49` status `ready` deltaP `58.2712` edge `0.2796` maxDD `-0.0059`
- `news_risk_high->unknown_1h` score `6.6392` n `49` status `ready` deltaP `1.8666` edge `0.5562` maxDD `-0.5632`
- `news_risk_high->index_24h` score `5.3604` n `49` status `ready` deltaP `44.523` edge `0.1641` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.2049` n `49` status `ready` deltaP `33.9547` edge `0.2563` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.124` n `49` status `ready` deltaP `44.4033` edge `0.0666` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.9679` n `33` status `ready` deltaP `12.5522` edge `0.2772` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.3764` n `31` status `ready` deltaP `26.8798` edge `0.1409` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.5439` n `32` status `ready` deltaP `17.5305` edge `0.1475` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
