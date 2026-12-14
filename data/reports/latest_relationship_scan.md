# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T12:22:29.575096+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `886.9069` n `48` status `ready` deltaP `3.6458` edge `73.8846` maxDD `0.0`
- `news_risk_high->unknown_4h` score `717.798` n `39` status `ready` deltaP `0.6918` edge `59.8191` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `353.2643` n `48` status `ready` deltaP `8.3841` edge `29.3828` maxDD `0.0`
- `market_context_high->unknown_1h` score `123.8545` n `48` status `ready` deltaP `2.7695` edge `10.3098` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.1442` n `48` status `ready` deltaP `28.9931` edge `1.0514` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.1581` n `48` status `ready` deltaP `26.0416` edge `0.9581` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7294` n `48` status `ready` deltaP `19.0972` edge `0.8137` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3002` n `48` status `ready` deltaP `28.3028` edge `0.0243` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1264` n `48` status `ready` deltaP `19.3598` edge `0.0704` maxDD `-0.1143`
- `market_context_high->index_24h` score `2.0277` n `48` status `ready` deltaP `28.125` edge `0.097` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.0113` n `48` status `ready` deltaP `23.0902` edge `0.1582` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.7678` n `39` status `ready` deltaP `22.4047` edge `0.0321` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2817` n `48` status `ready` deltaP `13.5604` edge `0.059` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.0481` n `48` status `ready` deltaP `15.7986` edge `0.0192` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9283` n `39` status `ready` deltaP `16.014` edge `0.0454` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.7566` n `39` status `ready` deltaP `14.2003` edge `0.003` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.7272` n `48` status `ready` deltaP `6.3516` edge `0.1047` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6361` n `48` status `ready` deltaP `14.8827` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.505` n `48` status `ready` deltaP `1.1179` edge `0.3228` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.4401` n `48` status `ready` deltaP `4.0045` edge `0.0976` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
