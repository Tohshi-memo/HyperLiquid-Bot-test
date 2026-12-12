# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T04:52:28.210810+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9323`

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

- `market_context_high->unknown_24h` score `649.8467` n `32` status `ready` deltaP `2.0833` edge `54.14` maxDD `0.0`
- `market_context_high->unknown_4h` score `369.3743` n `33` status `ready` deltaP `1.6953` edge `30.7804` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `70.0556` n `46` status `ready` deltaP `50.6944` edge `5.5` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.2918` n `46` status `ready` deltaP `3.6579` edge `4.7653` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.2987` n `46` status `ready` deltaP `36.4583` edge `3.9485` maxDD `0.0`
- `market_context_high->equity_24h` score `28.4272` n `32` status `ready` deltaP `43.0556` edge `2.0819` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.3462` n `33` status `ready` deltaP `43.0248` edge `1.1031` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.9762` n `46` status `ready` deltaP `36.5339` edge `1.105` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.5864` n `46` status `ready` deltaP `33.868` edge `0.862` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.6207` n `46` status `ready` deltaP `59.2844` edge `0.3274` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.3748` n `32` status `ready` deltaP `33.3333` edge `0.4827` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.5679` n `46` status `ready` deltaP `41.8026` edge `0.4009` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.8191` n `46` status `ready` deltaP `26.1268` edge `0.4737` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.3876` n `46` status `ready` deltaP `43.1386` edge `0.1662` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.2268` n `33` status `ready` deltaP `23.6235` edge `0.3288` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.0205` n `46` status `ready` deltaP `52.4323` edge `0.0816` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9651` n `33` status `ready` deltaP `10.0073` edge `0.2106` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.815` n `32` status `ready` deltaP `20.3125` edge `0.1379` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5621` n `46` status `ready` deltaP `32.1911` edge `0.017` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3348` n `46` status `ready` deltaP `10.2708` edge `0.2545` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
