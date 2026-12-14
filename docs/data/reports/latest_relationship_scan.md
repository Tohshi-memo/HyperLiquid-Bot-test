# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T13:07:35.206244+00:00`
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

- `market_context_high->unknown_24h` score `887.6905` n `48` status `ready` deltaP `3.6458` edge `73.9499` maxDD `0.0`
- `news_risk_high->unknown_4h` score `711.1008` n `39` status `ready` deltaP `0.6918` edge `59.261` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `346.5671` n `48` status `ready` deltaP `8.3841` edge `28.8247` maxDD `0.0`
- `market_context_high->unknown_1h` score `123.8869` n `48` status `ready` deltaP `2.7695` edge `10.3125` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.3239` n `48` status `ready` deltaP `29.5139` edge `1.0629` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.3677` n `48` status `ready` deltaP `26.5625` edge `0.9815` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7333` n `48` status `ready` deltaP `19.0972` edge `0.8142` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3002` n `48` status `ready` deltaP `28.3028` edge `0.0243` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.073` n `48` status `ready` deltaP `18.9024` edge `0.069` maxDD `-0.1143`
- `market_context_high->index_24h` score `2.061` n `48` status `ready` deltaP `28.6458` edge `0.0978` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.0222` n `48` status `ready` deltaP `23.0902` edge `0.1596` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.7144` n `39` status `ready` deltaP `21.9473` edge `0.0307` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2337` n `48` status `ready` deltaP `13.4107` edge `0.056` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.0957` n `48` status `ready` deltaP `16.3195` edge `0.0197` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.926` n `39` status `ready` deltaP `16.014` edge `0.0451` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.7624` n `48` status `ready` deltaP `6.6565` edge `0.1056` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `0.7566` n `39` status `ready` deltaP `14.2003` edge `0.003` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6283` n `48` status `ready` deltaP `14.733` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.4847` n `48` status `ready` deltaP `1.1179` edge `0.3202` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.3863` n `48` status `ready` deltaP `3.7051` edge `0.0927` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
