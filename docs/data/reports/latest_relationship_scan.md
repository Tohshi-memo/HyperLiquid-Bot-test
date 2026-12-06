# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T01:52:30.155047+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4233`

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

- `market_context_high->unknown_4h` score `968.0123` n `51` status `ready` deltaP `3.6585` edge `80.6433` maxDD `0.0`
- `market_context_high->unknown_1h` score `228.1538` n `51` status `ready` deltaP `3.7131` edge `18.9967` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.3056` n `51` status `ready` deltaP `69.9653` edge `5.2257` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.8394` n `51` status `ready` deltaP `65.2778` edge `4.4681` maxDD `0.0`
- `market_context_high->equity_24h` score `28.1524` n `51` status `ready` deltaP `38.1944` edge `2.0914` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4517` n `51` status `ready` deltaP `49.7998` edge `1.7643` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.1189` n `51` status `ready` deltaP `44.9008` edge `1.3517` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0321` n `51` status `ready` deltaP `35.7754` edge `0.4587` maxDD `-1.229`
- `market_context_high->index_24h` score `6.208` n `51` status `ready` deltaP `40.625` edge `0.2465` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0751` n `51` status `ready` deltaP `40.1859` edge `0.6033` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `3.5452` n `40` status `ready` deltaP `20.2439` edge `0.5596` maxDD `-14.8704`
- `news_risk_high->fx_4h` score `2.8239` n `40` status `ready` deltaP `33.2927` edge `0.0275` maxDD `-0.1304`
- `market_context_high->index_4h` score `2.0895` n `51` status `ready` deltaP `21.1352` edge `0.0609` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.9223` n `51` status `ready` deltaP `10.5906` edge `0.2962` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4278` n `51` status `ready` deltaP `7.1328` edge `0.232` maxDD `-5.387`
- `news_risk_high->crypto_major_1h` score `1.1486` n `52` status `ready` deltaP `9.5348` edge `0.2121` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `0.7778` n `52` status `ready` deltaP `0.3454` edge `0.1755` maxDD `-6.039`
- `news_risk_high->crypto_major_4h` score `0.549` n `40` status `ready` deltaP `9.6037` edge `0.2769` maxDD `-17.6435`
- `market_context_high->commodity_4h` score `0.3911` n `51` status `ready` deltaP `4.9856` edge `0.0756` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3251` n `51` status `ready` deltaP `8.1807` edge `0.0009` maxDD `-0.2674`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
