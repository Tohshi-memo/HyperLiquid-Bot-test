# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T12:52:35.358065+00:00`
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

- `market_context_high->unknown_24h` score `887.4745` n `48` status `ready` deltaP `3.6458` edge `73.9319` maxDD `0.0`
- `news_risk_high->unknown_4h` score `711.1044` n `39` status `ready` deltaP `0.6918` edge `59.2613` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `346.5707` n `48` status `ready` deltaP `8.3841` edge `28.825` maxDD `0.0`
- `market_context_high->unknown_1h` score `123.8713` n `48` status `ready` deltaP `2.7695` edge `10.3112` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.2632` n `48` status `ready` deltaP `29.3403` edge `1.059` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.294` n `48` status `ready` deltaP `26.3889` edge `0.9732` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7302` n `48` status `ready` deltaP `19.0972` edge `0.8138` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3002` n `48` status `ready` deltaP `28.3028` edge `0.0243` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.09` n `48` status `ready` deltaP `19.0549` edge `0.0694` maxDD `-0.1143`
- `market_context_high->index_24h` score `2.0497` n `48` status `ready` deltaP `28.4722` edge `0.0975` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.0183` n `48` status `ready` deltaP `23.0902` edge `0.1591` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.7314` n `39` status `ready` deltaP `22.0998` edge `0.0311` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2601` n `48` status `ready` deltaP `13.5604` edge `0.0572` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.0807` n `48` status `ready` deltaP `16.1459` edge `0.0196` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9283` n `39` status `ready` deltaP `16.014` edge `0.0454` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.766` n `48` status `ready` deltaP `6.6565` edge `0.1059` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `0.7566` n `39` status `ready` deltaP `14.2003` edge `0.003` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6283` n `48` status `ready` deltaP `14.733` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.4964` n `48` status `ready` deltaP `1.1179` edge `0.3217` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.4074` n `48` status `ready` deltaP `3.8548` edge `0.0944` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
