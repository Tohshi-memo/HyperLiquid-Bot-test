# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T23:52:26.631768+00:00`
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

- `market_context_high->unknown_24h` score `744.639` n `31` status `ready` deltaP `3.2929` edge `62.0313` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `78.9166` n `49` status `ready` deltaP `45.0041` edge `6.388` maxDD `-7.9314`
- `news_risk_high->unknown_24h` score `67.3494` n `49` status `ready` deltaP `3.2929` edge `5.5905` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `65.5287` n `49` status `ready` deltaP `37.6083` edge `5.21` maxDD `0.0`
- `market_context_high->unknown_4h` score `28.948` n `31` status `ready` deltaP `2.8718` edge `2.4037` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.9347` n `31` status `ready` deltaP `45.7539` edge `2.1062` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `26.8271` n `31` status `ready` deltaP `34.3825` edge `2.0134` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.7509` n `31` status `ready` deltaP `54.4207` edge `1.5331` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `16.9325` n `31` status `ready` deltaP `15.6426` edge `1.5534` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.696` n `49` status `ready` deltaP `39.6315` edge `1.061` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5855` n `49` status `ready` deltaP `34.0125` edge `1.0422` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `13.1708` n `49` status `ready` deltaP `2.166` edge `1.0985` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `10.8848` n `49` status `ready` deltaP `30.6589` edge `0.7823` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.3175` n `31` status `ready` deltaP `31.7123` edge `0.6991` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.1079` n `49` status `ready` deltaP `52.2053` edge `0.1652` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.7109` n `49` status `ready` deltaP `34.4746` edge `0.295` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.19` n `49` status `ready` deltaP `44.523` edge `0.1499` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.09` n `31` status `ready` deltaP `17.061` edge `0.3391` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0724` n `49` status `ready` deltaP `44.4033` edge `0.0623` maxDD `-0.183`
- `market_context_high->equity_4h` score `3.4298` n `31` status `ready` deltaP `19.3941` edge `0.2089` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
