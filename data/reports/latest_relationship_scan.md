# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T09:52:26.814626+00:00`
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

- `market_context_high->unknown_24h` score `811.9739` n `31` status `ready` deltaP `3.2986` edge `67.6425` maxDD `0.0`
- `news_risk_high->unknown_24h` score `134.6843` n `49` status `ready` deltaP `3.2986` edge `11.2017` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.068` n `49` status `ready` deltaP `44.0512` edge `6.4903` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.9704` n `49` status `ready` deltaP `39.4097` edge `5.4848` maxDD `0.0`
- `market_context_high->equity_24h` score `30.2932` n `31` status `ready` deltaP `47.5694` edge `2.2073` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.2688` n `31` status `ready` deltaP `36.1839` edge `2.2882` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `20.8962` n `31` status `ready` deltaP `51.0671` edge `1.4009` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.0839` n `31` status `ready` deltaP `14.6897` edge `1.6557` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `17.0545` n `49` status `ready` deltaP `41.447` edge `1.1621` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.7308` n `49` status `ready` deltaP `30.6589` edge `0.91` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.3369` n `49` status `ready` deltaP `27.0003` edge `0.6777` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `8.7696` n `31` status `ready` deltaP `28.0537` edge `0.5945` maxDD `-2.0577`
- `news_risk_high->unknown_1h` score `7.2969` n `49` status `ready` deltaP `1.5672` edge `0.613` maxDD `-0.5632`
- `news_risk_high->commodity_24h` score `7.2342` n `49` status `ready` deltaP `41.3513` edge `0.3761` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.5559` n `49` status `ready` deltaP `47.5659` edge `0.1601` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.3793` n `49` status `ready` deltaP `48.8273` edge `0.127` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.7457` n `31` status `ready` deltaP `16.6119` edge `0.3134` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2874` n `49` status `ready` deltaP `45.4704` edge `0.0731` maxDD `-0.183`
- `market_context_high->index_24h` score `3.5718` n `31` status `ready` deltaP `29.9227` edge `0.1369` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3761` n `49` status `ready` deltaP `30.2265` edge `0.0146` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
