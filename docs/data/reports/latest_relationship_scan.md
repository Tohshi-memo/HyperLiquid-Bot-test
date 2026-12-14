# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T13:22:27.999086+00:00`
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

- `market_context_high->unknown_24h` score `887.9077` n `48` status `ready` deltaP `3.6458` edge `73.968` maxDD `0.0`
- `news_risk_high->unknown_4h` score `711.1164` n `39` status `ready` deltaP `0.6918` edge `59.2623` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `346.5827` n `48` status `ready` deltaP `8.3841` edge `28.826` maxDD `0.0`
- `market_context_high->unknown_1h` score `123.8833` n `48` status `ready` deltaP `2.7695` edge `10.3122` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.3918` n `48` status `ready` deltaP `29.6875` edge `1.0674` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.4524` n `48` status `ready` deltaP `26.7361` edge `0.9912` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7411` n `48` status `ready` deltaP `19.0972` edge `0.8152` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3136` n `48` status `ready` deltaP `28.4553` edge `0.0244` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.0724` n `48` status `ready` deltaP `28.8194` edge `0.0981` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.0573` n `48` status `ready` deltaP `18.75` edge `0.0687` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.0269` n `48` status `ready` deltaP `23.0902` edge `0.1602` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.6987` n `39` status `ready` deltaP `21.7949` edge `0.0304` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.217` n `48` status `ready` deltaP `13.261` edge `0.0556` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.112` n `48` status `ready` deltaP `16.4931` edge `0.0199` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9252` n `39` status `ready` deltaP `16.014` edge `0.045` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.77` n `39` status `ready` deltaP `14.3528` edge `0.0031` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.7612` n `48` status `ready` deltaP `6.6565` edge `0.1055` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6361` n `48` status `ready` deltaP `14.8827` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.4769` n `48` status `ready` deltaP `1.1179` edge `0.3192` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.3801` n `48` status `ready` deltaP `3.7051` edge `0.0919` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
