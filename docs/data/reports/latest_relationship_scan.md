# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T09:22:40.999971+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10101`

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

- `market_context_high->unknown_24h` score `796.3487` n `31` status `ready` deltaP `3.2986` edge `66.3404` maxDD `0.0`
- `news_risk_high->unknown_24h` score `119.0591` n `49` status `ready` deltaP `3.2986` edge `9.8996` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.1978` n `49` status `ready` deltaP `44.3984` edge `6.4988` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `69.0762` n `49` status `ready` deltaP `39.7569` edge `5.4913` maxDD `0.0`
- `market_context_high->equity_24h` score `30.4673` n `31` status `ready` deltaP `47.9167` edge `2.2195` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.3746` n `31` status `ready` deltaP `36.5311` edge `2.2947` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `20.9622` n `31` status `ready` deltaP `51.0671` edge `1.4064` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.2137` n `31` status `ready` deltaP `15.0369` edge `1.6642` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `17.2287` n `49` status `ready` deltaP `41.7943` edge `1.1743` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.7968` n `49` status `ready` deltaP `30.6589` edge `0.9155` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.3393` n `49` status `ready` deltaP `27.0003` edge `0.6779` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `8.772` n `31` status `ready` deltaP `28.0537` edge `0.5947` maxDD `-2.0577`
- `news_risk_high->unknown_1h` score `8.3649` n `49` status `ready` deltaP `1.5672` edge `0.702` maxDD `-0.5632`
- `news_risk_high->commodity_24h` score `7.2534` n `49` status `ready` deltaP `41.3513` edge `0.3777` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.5981` n `49` status `ready` deltaP `47.9131` edge `0.1613` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.3961` n `49` status `ready` deltaP `48.8273` edge `0.1284` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.7937` n `31` status `ready` deltaP `16.7616` edge `0.3164` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.291` n `49` status `ready` deltaP `45.4704` edge `0.0734` maxDD `-0.183`
- `market_context_high->index_24h` score `3.614` n `31` status `ready` deltaP `30.2699` edge `0.1381` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3773` n `49` status `ready` deltaP `30.2265` edge `0.0147` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
