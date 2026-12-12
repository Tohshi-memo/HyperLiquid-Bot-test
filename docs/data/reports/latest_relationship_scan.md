# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T05:07:28.928611+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9659`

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

- `market_context_high->unknown_24h` score `750.1199` n `33` status `ready` deltaP `2.0833` edge `62.4961` maxDD `0.0`
- `market_context_high->unknown_4h` score `369.4477` n `33` status `ready` deltaP `1.8477` edge `30.7855` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `70.0532` n `46` status `ready` deltaP `50.6944` edge `5.4998` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.4981` n `46` status `ready` deltaP `3.8076` edge `4.7815` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.2608` n `46` status `ready` deltaP `36.2847` edge `3.9465` maxDD `0.0`
- `market_context_high->equity_24h` score `28.3444` n `33` status `ready` deltaP `43.0556` edge `2.075` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.3606` n `33` status `ready` deltaP `43.0248` edge `1.1043` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.9342` n `46` status `ready` deltaP `36.5339` edge `1.1015` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.6008` n `46` status `ready` deltaP `33.868` edge `0.8632` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.5936` n `46` status `ready` deltaP `59.1108` edge `0.3263` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.2772` n `33` status `ready` deltaP `33.2544` edge `0.4751` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.6058` n `46` status `ready` deltaP `41.9762` edge `0.4029` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.8263` n `46` status `ready` deltaP `26.1268` edge `0.4743` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.3666` n `46` status `ready` deltaP `42.965` edge `0.1656` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.234` n `33` status `ready` deltaP `23.6235` edge `0.3294` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.0351` n `46` status `ready` deltaP `52.5848` edge `0.0818` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9771` n `33` status `ready` deltaP `10.0073` edge `0.2116` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.9253` n `33` status `ready` deltaP `20.8965` edge `0.1432` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5487` n `46` status `ready` deltaP `32.0387` edge `0.0169` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3468` n `46` status `ready` deltaP `10.2708` edge `0.2555` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
