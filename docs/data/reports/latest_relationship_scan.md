# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T14:37:27.601534+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5751`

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

- `market_context_high->unknown_4h` score `766.3385` n `36` status `ready` deltaP `4.1159` edge `63.8341` maxDD `0.0`
- `market_context_high->unknown_1h` score `248.801` n `36` status `ready` deltaP `2.5282` edge `20.7252` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `66.7928` n `36` status `ready` deltaP `71.875` edge `5.0869` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.1252` n `36` status `ready` deltaP `66.8403` edge `4.4815` maxDD `0.0`
- `market_context_high->equity_24h` score `30.6584` n `36` status `ready` deltaP `41.3194` edge `2.2794` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.2822` n `36` status `ready` deltaP `55.149` edge `1.8276` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.8414` n `36` status `ready` deltaP `50.4573` edge `1.4004` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.5019` n `53` status `ready` deltaP `35.2853` edge `1.1198` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6013` n `53` status `ready` deltaP `31.5894` edge `0.8358` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4749` n `36` status `ready` deltaP `29.5139` edge `0.7685` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.4125` n `36` status `ready` deltaP `39.4139` edge `0.4471` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7913` n `36` status `ready` deltaP `47.9167` edge `0.2465` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3872` n `36` status `ready` deltaP `19.2781` edge `0.4718` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4811` n `36` status `ready` deltaP `16.5835` edge `0.394` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3993` n `53` status `ready` deltaP `41.1557` edge `0.0272` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1359` n `53` status `ready` deltaP `37.4972` edge `0.0356` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8206` n `53` status `ready` deltaP `11.993` edge `0.2835` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3301` n `36` status `ready` deltaP `19.2582` edge `0.1087` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0147` n `36` status `ready` deltaP `20.2744` edge `0.0604` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4449` n `53` status `ready` deltaP `5.5248` edge `0.1799` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
