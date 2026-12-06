# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T14:22:26.906823+00:00`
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

- `market_context_high->unknown_4h` score `765.2285` n `36` status `ready` deltaP `4.1159` edge `63.7416` maxDD `0.0`
- `market_context_high->unknown_1h` score `257.4326` n `36` status `ready` deltaP `2.5282` edge `21.4445` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `66.9639` n `36` status `ready` deltaP `72.0486` edge `5.1` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.2735` n `36` status `ready` deltaP `67.0139` edge `4.4927` maxDD `0.0`
- `market_context_high->equity_24h` score `30.6548` n `36` status `ready` deltaP `41.3194` edge `2.2791` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.311` n `36` status `ready` deltaP `55.149` edge `1.83` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.8642` n `36` status `ready` deltaP `50.4573` edge `1.4023` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.5307` n `53` status `ready` deltaP `35.2853` edge `1.1222` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6241` n `53` status `ready` deltaP `31.5894` edge `0.8377` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4761` n `36` status `ready` deltaP `29.5139` edge `0.7686` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.4245` n `36` status `ready` deltaP `39.4139` edge `0.4481` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7889` n `36` status `ready` deltaP `47.9167` edge `0.2463` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.4016` n `36` status `ready` deltaP `19.2781` edge `0.473` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4883` n `36` status `ready` deltaP `16.5835` edge `0.3946` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.4115` n `53` status `ready` deltaP `41.3081` edge `0.0272` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1347` n `53` status `ready` deltaP `37.4972` edge `0.0355` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.835` n `53` status `ready` deltaP `11.993` edge `0.2847` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3289` n `36` status `ready` deltaP `19.2582` edge `0.1086` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0159` n `36` status `ready` deltaP `20.2744` edge `0.0605` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4521` n `53` status `ready` deltaP `5.5248` edge `0.1805` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
