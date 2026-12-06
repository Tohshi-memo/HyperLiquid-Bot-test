# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T20:52:26.070910+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5875`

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

- `market_context_high->unknown_4h` score `762.0281` n `36` status `ready` deltaP `4.1159` edge `63.4749` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.5234` n `36` status `ready` deltaP `2.5282` edge `19.2854` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `61.6156` n `36` status `ready` deltaP `67.5347` edge `4.6844` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.8228` n `36` status `ready` deltaP `62.5` edge `4.1519` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5036` n `36` status `ready` deltaP `41.3194` edge `2.2665` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.4035` n `36` status `ready` deltaP `53.0149` edge `1.7686` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.2048` n `36` status `ready` deltaP `49.0854` edge `1.3565` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.6232` n `53` status `ready` deltaP `33.1512` edge `1.0608` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9647` n `53` status `ready` deltaP `30.2175` edge `0.7919` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.0665` n `36` status `ready` deltaP `26.3889` edge `0.7553` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.8552` n `36` status `ready` deltaP `37.1273` edge `0.4159` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8417` n `36` status `ready` deltaP `47.9167` edge `0.2507` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.1582` n `36` status `ready` deltaP `18.3799` edge `0.4587` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.3756` n `36` status `ready` deltaP `16.2841` edge `0.3872` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2604` n `53` status `ready` deltaP `39.4789` edge `0.0268` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1763` n `53` status `ready` deltaP `38.1069` edge `0.0349` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5915` n `53` status `ready` deltaP `11.0948` edge `0.2704` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3705` n `36` status `ready` deltaP `19.8679` edge `0.108` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.8057` n `36` status `ready` deltaP `18.2927` edge `0.0562` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.3394` n `53` status `ready` deltaP `5.2254` edge `0.1731` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
