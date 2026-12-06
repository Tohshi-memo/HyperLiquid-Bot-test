# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T18:37:29.391252+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5859`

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

- `market_context_high->unknown_4h` score `727.5689` n `36` status `ready` deltaP `4.1159` edge `60.6033` maxDD `0.0`
- `market_context_high->unknown_1h` score `239.1422` n `36` status `ready` deltaP `2.5282` edge `19.9203` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `63.4926` n `36` status `ready` deltaP `69.0972` edge `4.8304` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `56.269` n `36` status `ready` deltaP `64.0625` edge `4.262` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5864` n `36` status `ready` deltaP `41.3194` edge `2.2734` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.6841` n `36` status `ready` deltaP `53.7771` edge `1.7869` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.3756` n `36` status `ready` deltaP `49.3902` edge `1.3687` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.9037` n `53` status `ready` deltaP `33.9134` edge `1.0791` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1355` n `53` status `ready` deltaP `30.5223` edge `0.8041` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.2947` n `36` status `ready` deltaP `27.9514` edge `0.7639` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.0799` n `36` status `ready` deltaP `38.3468` edge `0.4265` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8225` n `36` status `ready` deltaP `47.9167` edge `0.2491` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.386` n `36` status `ready` deltaP `19.2781` edge `0.4717` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5506` n `36` status `ready` deltaP `17.0326` edge `0.3968` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2604` n `53` status `ready` deltaP `39.4789` edge `0.0268` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1809` n `53` status `ready` deltaP `37.9545` edge `0.0363` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8194` n `53` status `ready` deltaP `11.993` edge `0.2834` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3751` n `36` status `ready` deltaP `19.7155` edge `0.1094` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.8653` n `36` status `ready` deltaP `18.9024` edge `0.0571` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5145` n `53` status `ready` deltaP `5.9739` edge `0.1827` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
