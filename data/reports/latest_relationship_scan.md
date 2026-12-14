# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T10:22:32.455684+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9211`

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

- `market_context_high->unknown_24h` score `882.016` n `48` status `ready` deltaP `3.125` edge `73.4805` maxDD `0.0`
- `news_risk_high->unknown_4h` score `747.1968` n `39` status `ready` deltaP `0.6918` edge `62.269` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `382.6631` n `48` status `ready` deltaP `8.3841` edge `31.8327` maxDD `0.0`
- `market_context_high->unknown_1h` score `102.8713` n `48` status `ready` deltaP `2.7695` edge `8.5612` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.7451` n `48` status `ready` deltaP `27.6042` edge `1.0274` maxDD `-2.2802`
- `market_context_high->equity_24h` score `7.678` n `48` status `ready` deltaP `24.6527` edge `0.9058` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.8511` n `48` status `ready` deltaP `19.0972` edge `0.8293` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.355` n `48` status `ready` deltaP `28.9126` edge `0.0248` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1386` n `48` status `ready` deltaP `19.5122` edge `0.0704` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9684` n `48` status `ready` deltaP `23.0902` edge `0.1527` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.9657` n `48` status `ready` deltaP `27.0833` edge `0.096` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.78` n `39` status `ready` deltaP `22.5571` edge `0.0321` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.3453` n `48` status `ready` deltaP `13.8598` edge `0.0623` maxDD `-2.0741`
- `market_context_high->fx_24h` score `0.9908` n `48` status `ready` deltaP `15.2778` edge `0.0179` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9787` n `39` status `ready` deltaP `16.6237` edge `0.0478` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8114` n `39` status `ready` deltaP `14.8101` edge `0.0035` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.7316` n `48` status `ready` deltaP `6.0467` edge `0.1071` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6182` n `48` status `ready` deltaP `14.5833` edge `0.0038` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.6025` n `48` status `ready` deltaP `1.1179` edge `0.3353` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.5586` n `48` status `ready` deltaP `5.0524` edge `0.1058` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
