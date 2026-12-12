# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T02:53:07.138453+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9052`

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

- `market_context_high->unknown_24h` score `549.8219` n `31` status `ready` deltaP `2.0833` edge `45.8046` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.6239` n `33` status `ready` deltaP `1.3904` edge `30.7199` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.86` n `46` status `ready` deltaP `50.6944` edge `5.4837` maxDD `0.0`
- `news_risk_high->unknown_1h` score `55.9395` n `46` status `ready` deltaP `2.9094` edge `4.6576` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.2171` n `46` status `ready` deltaP `36.4583` edge `3.9417` maxDD `0.0`
- `market_context_high->equity_24h` score `28.9199` n `31` status `ready` deltaP `43.2292` edge `2.1218` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.2925` n `46` status `ready` deltaP `36.7075` edge `1.1302` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `16.1326` n `33` status `ready` deltaP `43.0248` edge `1.0853` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `12.3728` n `46` status `ready` deltaP `33.868` edge `0.8442` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.8578` n `46` status `ready` deltaP `60.6733` edge `0.3379` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.5611` n `31` status `ready` deltaP `33.2325` edge `0.4989` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.2528` n `46` status `ready` deltaP `40.4137` edge `0.3839` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.5567` n `46` status `ready` deltaP `25.517` edge `0.4559` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.5516` n `46` status `ready` deltaP `44.5275` edge `0.1706` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.9644` n `33` status `ready` deltaP `23.0137` edge `0.311` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.9159` n `46` status `ready` deltaP `51.3653` edge `0.08` maxDD `-0.0221`
- `market_context_high->index_24h` score `2.8616` n `31` status `ready` deltaP `20.8949` edge `0.1379` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `2.8235` n `33` status `ready` deltaP `9.8576` edge `0.1998` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6645` n `46` status `ready` deltaP `33.4106` edge `0.0174` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.4584` n `31` status `ready` deltaP `29.0827` edge `0.0376` maxDD `-0.1297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
