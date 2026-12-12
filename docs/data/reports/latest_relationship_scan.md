# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T04:07:27.436547+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9072`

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

- `market_context_high->unknown_24h` score `552.8735` n `31` status `ready` deltaP `2.0833` edge `46.0589` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.9529` n `33` status `ready` deltaP `1.5429` edge `30.7463` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.9956` n `46` status `ready` deltaP `50.6944` edge `5.495` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.7974` n `46` status `ready` deltaP `3.5082` edge `4.7251` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.2999` n `46` status `ready` deltaP `36.4583` edge `3.9486` maxDD `0.0`
- `market_context_high->equity_24h` score `28.7188` n `31` status `ready` deltaP `43.0556` edge `2.1062` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.2934` n `33` status `ready` deltaP `43.0248` edge `1.0987` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.0914` n `46` status `ready` deltaP `36.5339` edge `1.1146` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.5336` n `46` status `ready` deltaP `33.868` edge `0.8576` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.7079` n `46` status `ready` deltaP `59.8053` edge `0.3312` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.6439` n `31` status `ready` deltaP `33.2325` edge `0.5058` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.4506` n `46` status `ready` deltaP `41.2817` edge `0.3946` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.7697` n `46` status `ready` deltaP `25.9743` edge `0.4706` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.4485` n `46` status `ready` deltaP `43.6594` edge `0.1678` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.1774` n `33` status `ready` deltaP `23.471` edge `0.3257` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.9767` n `46` status `ready` deltaP `51.975` edge `0.081` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9111` n `33` status `ready` deltaP `10.0073` edge `0.2061` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.7585` n `31` status `ready` deltaP `20.0268` edge `0.1351` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5999` n `46` status `ready` deltaP `32.6485` edge `0.0171` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.5398` n `31` status `ready` deltaP `29.9508` edge `0.0386` maxDD `-0.1297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
