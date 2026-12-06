# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T22:22:37.878750+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5803`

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

- `market_context_high->unknown_4h` score `830.0561` n `36` status `ready` deltaP `4.1159` edge `69.1439` maxDD `0.0`
- `market_context_high->unknown_1h` score `228.5978` n `36` status `ready` deltaP `2.5282` edge `19.0416` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `60.8714` n `36` status `ready` deltaP `67.1875` edge `4.6247` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.3632` n `36` status `ready` deltaP `62.5` edge `4.1136` maxDD `0.0`
- `market_context_high->equity_24h` score `30.614` n `36` status `ready` deltaP `41.3194` edge `2.2757` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.4759` n `36` status `ready` deltaP `53.3198` edge `1.7726` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.2688` n `36` status `ready` deltaP `49.3902` edge `1.3598` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.6956` n `53` status `ready` deltaP `33.4561` edge `1.0648` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0287` n `53` status `ready` deltaP `30.5223` edge `0.7952` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `9.9208` n `36` status `ready` deltaP `25.3473` edge `0.7501` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.9931` n `36` status `ready` deltaP `38.042` edge `0.4213` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8621` n `36` status `ready` deltaP `47.9167` edge `0.2524` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.127` n `36` status `ready` deltaP `18.3799` edge `0.4561` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.3252` n `36` status `ready` deltaP `16.1344` edge `0.384` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2725` n `53` status `ready` deltaP `39.6313` edge `0.0268` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1423` n `53` status `ready` deltaP `37.802` edge `0.0341` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5603` n `53` status `ready` deltaP `11.0948` edge `0.2678` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3365` n `36` status `ready` deltaP `19.563` edge `0.1072` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.8909` n `36` status `ready` deltaP `19.2073` edge `0.0572` maxDD `-0.214`
- `news_risk_high->metal_4h` score `1.3553` n `53` status `ready` deltaP `20.9561` edge `0.0082` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
