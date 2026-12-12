# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T04:22:40.928368+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8986`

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

- `market_context_high->unknown_24h` score `548.1215` n `31` status `ready` deltaP `2.0833` edge `45.6629` maxDD `0.0`
- `market_context_high->unknown_4h` score `369.3057` n `33` status `ready` deltaP `1.5429` edge `30.7757` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `70.0208` n `46` status `ready` deltaP `50.6944` edge `5.4971` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.107` n `46` status `ready` deltaP `3.5082` edge `4.7509` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.3047` n `46` status `ready` deltaP `36.4583` edge `3.949` maxDD `0.0`
- `market_context_high->equity_24h` score `28.6816` n `31` status `ready` deltaP `43.0556` edge `2.1031` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.3186` n `33` status `ready` deltaP `43.0248` edge `1.1008` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.0542` n `46` status `ready` deltaP `36.5339` edge `1.1115` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.5588` n `46` status `ready` deltaP `33.868` edge `0.8597` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.6785` n `46` status `ready` deltaP `59.6317` edge `0.3299` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.6487` n `31` status `ready` deltaP `33.2325` edge `0.5062` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.4897` n `46` status `ready` deltaP `41.4553` edge `0.3967` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.7987` n `46` status `ready` deltaP `26.1268` edge `0.472` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.4286` n `46` status `ready` deltaP `43.4858` edge `0.1673` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.2064` n `33` status `ready` deltaP `23.6235` edge `0.3271` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.9913` n `46` status `ready` deltaP `52.1275` edge `0.0812` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9219` n `33` status `ready` deltaP `10.0073` edge `0.207` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.7387` n `31` status `ready` deltaP `19.8532` edge `0.1346` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5865` n `46` status `ready` deltaP `32.496` edge `0.017` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.5549` n `31` status `ready` deltaP `30.1244` edge `0.0387` maxDD `-0.1297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
