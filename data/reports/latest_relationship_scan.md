# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T21:07:27.033166+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5827`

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

- `market_context_high->unknown_4h` score `764.3729` n `36` status `ready` deltaP `4.1159` edge `63.6703` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.545` n `36` status `ready` deltaP `2.5282` edge `19.2872` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `61.4433` n `36` status `ready` deltaP `67.3611` edge `4.6712` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.7028` n `36` status `ready` deltaP `62.5` edge `4.1419` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5096` n `36` status `ready` deltaP `41.3194` edge `2.267` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.4217` n `36` status `ready` deltaP `53.1673` edge `1.7691` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.2048` n `36` status `ready` deltaP `49.0854` edge `1.3565` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.6414` n `53` status `ready` deltaP `33.3036` edge `1.0613` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9647` n `53` status `ready` deltaP `30.2175` edge `0.7919` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.0418` n `36` status `ready` deltaP `26.2153` edge `0.7544` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.883` n `36` status `ready` deltaP `37.2798` edge `0.4172` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8441` n `36` status `ready` deltaP `47.9167` edge `0.2509` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.1474` n `36` status `ready` deltaP `18.3799` edge `0.4578` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.3468` n `36` status `ready` deltaP `16.1344` edge `0.3858` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.247` n `53` status `ready` deltaP `39.3264` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1727` n `53` status `ready` deltaP `38.1069` edge `0.0346` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5807` n `53` status `ready` deltaP `11.0948` edge `0.2695` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3669` n `36` status `ready` deltaP `19.8679` edge `0.1077` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.8203` n `36` status `ready` deltaP `18.4451` edge `0.0564` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.3106` n `53` status `ready` deltaP `5.0757` edge `0.1717` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
