# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T23:07:35.278445+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10880`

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

- `market_context_high->unknown_24h` score `779.8326` n `31` status `ready` deltaP `3.2929` edge `64.9641` maxDD `0.0`
- `news_risk_high->unknown_24h` score `102.543` n `49` status `ready` deltaP `3.2929` edge `8.5233` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `79.5226` n `49` status `ready` deltaP `45.0041` edge `6.4385` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `66.2595` n `49` status `ready` deltaP `37.6083` edge `5.2709` maxDD `0.0`
- `market_context_high->unknown_4h` score `36.0844` n `31` status `ready` deltaP `2.8718` edge `2.9984` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.9275` n `31` status `ready` deltaP `45.7539` edge `2.1056` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `27.5579` n `31` status `ready` deltaP `34.3825` edge `2.0743` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.7629` n `31` status `ready` deltaP `54.4207` edge `1.5341` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `17.5385` n `31` status `ready` deltaP `15.6426` edge `1.6039` maxDD `-16.7312`
- `news_risk_high->unknown_1h` score `16.1948` n `49` status `ready` deltaP `2.166` edge `1.3505` maxDD `-0.5632`
- `news_risk_high->equity_24h` score `15.6888` n `49` status `ready` deltaP `39.6315` edge `1.0604` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5975` n `49` status `ready` deltaP `34.0125` edge `1.0432` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.9028` n `49` status `ready` deltaP `30.6589` edge `0.7838` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.3355` n `31` status `ready` deltaP `31.7123` edge `0.7006` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `5.9679` n `49` status `ready` deltaP `51.6854` edge `0.157` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.7685` n `49` status `ready` deltaP `34.4746` edge `0.2998` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1924` n `49` status `ready` deltaP `44.523` edge `0.1501` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.0829` n `31` status `ready` deltaP `16.9113` edge `0.3395` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.07` n `49` status `ready` deltaP `44.4033` edge `0.0621` maxDD `-0.183`
- `market_context_high->equity_4h` score `3.485` n `31` status `ready` deltaP `19.3941` edge `0.2135` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
