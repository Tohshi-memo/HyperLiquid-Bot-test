# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T15:22:24.656364+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5753`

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

- `market_context_high->unknown_4h` score `764.0309` n `36` status `ready` deltaP `4.1159` edge `63.6418` maxDD `0.0`
- `market_context_high->unknown_1h` score `241.1631` n `36` status `ready` deltaP `2.3785` edge `20.0897` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `66.1991` n `36` status `ready` deltaP `71.3542` edge `5.0409` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.5808` n `36` status `ready` deltaP `66.3194` edge `4.4396` maxDD `0.0`
- `market_context_high->equity_24h` score `30.644` n `36` status `ready` deltaP `41.3194` edge `2.2782` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.2342` n `36` status `ready` deltaP `55.149` edge `1.8236` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.7946` n `36` status `ready` deltaP `50.4573` edge `1.3965` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.4539` n `53` status `ready` deltaP `35.2853` edge `1.1158` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5545` n `53` status `ready` deltaP `31.5894` edge `0.8319` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4737` n `36` status `ready` deltaP `29.5139` edge `0.7684` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3813` n `36` status `ready` deltaP `39.4139` edge `0.4445` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7985` n `36` status `ready` deltaP `47.9167` edge `0.2471` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3716` n `36` status `ready` deltaP `19.2781` edge `0.4705` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4895` n `36` status `ready` deltaP `16.7332` edge `0.3937` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3737` n `53` status `ready` deltaP `40.8508` edge `0.0271` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1371` n `53` status `ready` deltaP `37.4972` edge `0.0357` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.805` n `53` status `ready` deltaP `11.993` edge `0.2822` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3313` n `36` status `ready` deltaP `19.2582` edge `0.1088` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0087` n `36` status `ready` deltaP `20.2744` edge `0.0599` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4533` n `53` status `ready` deltaP `5.6745` edge `0.1796` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
