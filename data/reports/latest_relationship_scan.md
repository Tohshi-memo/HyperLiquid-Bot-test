# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T02:07:27.179529+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4261`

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

- `market_context_high->unknown_4h` score `965.1707` n `51` status `ready` deltaP `3.6585` edge `80.4065` maxDD `0.0`
- `market_context_high->unknown_1h` score `228.1502` n `51` status `ready` deltaP `3.7131` edge `18.9964` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.2864` n `51` status `ready` deltaP `69.9653` edge `5.2241` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.7583` n `51` status `ready` deltaP `65.1042` edge `4.4625` maxDD `0.0`
- `market_context_high->equity_24h` score `28.1596` n `51` status `ready` deltaP `38.1944` edge `2.092` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4469` n `51` status `ready` deltaP `49.7998` edge `1.7639` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.0984` n `51` status `ready` deltaP `44.7484` edge `1.351` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0551` n `51` status `ready` deltaP `35.9278` edge `0.4596` maxDD `-1.229`
- `market_context_high->index_24h` score `6.2255` n `51` status `ready` deltaP `40.7986` edge `0.2468` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0629` n `51` status `ready` deltaP `40.0123` edge `0.6029` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `3.5606` n `41` status `ready` deltaP `20.8842` edge `0.5573` maxDD `-14.8704`
- `news_risk_high->fx_4h` score `2.6118` n `41` status `ready` deltaP `31.4025` edge `0.0266` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.1176` n `53` status `ready` deltaP `10.2559` edge `0.2365` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.1053` n `51` status `ready` deltaP `21.2877` edge `0.0612` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8958` n `51` status `ready` deltaP `10.4409` edge `0.2938` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4122` n `51` status `ready` deltaP `6.9831` edge `0.231` maxDD `-5.387`
- `news_risk_high->crypto_alt_1h` score `0.9239` n `53` status `ready` deltaP `1.2117` edge `0.1819` maxDD `-6.039`
- `news_risk_high->crypto_major_4h` score `0.7442` n `41` status `ready` deltaP `10.8232` edge `0.2938` maxDD `-17.6435`
- `market_context_high->commodity_4h` score `0.3789` n `51` status `ready` deltaP `4.8332` edge `0.0756` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3251` n `51` status `ready` deltaP `8.1807` edge `0.0009` maxDD `-0.2674`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
