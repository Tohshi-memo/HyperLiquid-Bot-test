# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T15:52:28.979921+00:00`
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

- `market_context_high->unknown_4h` score `764.6657` n `36` status `ready` deltaP `4.1159` edge `63.6947` maxDD `0.0`
- `market_context_high->unknown_1h` score `234.1395` n `36` status `ready` deltaP `2.3785` edge `19.5044` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `65.7082` n `36` status `ready` deltaP `71.0069` edge `5.0023` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.1342` n `36` status `ready` deltaP `65.9722` edge `4.4047` maxDD `0.0`
- `market_context_high->equity_24h` score `30.6104` n `36` status `ready` deltaP `41.3194` edge `2.2754` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.161` n `36` status `ready` deltaP `55.149` edge `1.8175` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.7394` n `36` status `ready` deltaP `50.4573` edge `1.3919` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.3807` n `53` status `ready` deltaP `35.2853` edge `1.1097` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4993` n `53` status `ready` deltaP `31.5894` edge `0.8273` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4737` n `36` status `ready` deltaP `29.5139` edge `0.7684` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3633` n `36` status `ready` deltaP `39.4139` edge `0.443` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8009` n `36` status `ready` deltaP `47.9167` edge `0.2473` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3572` n `36` status `ready` deltaP `19.2781` edge `0.4693` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4751` n `36` status `ready` deltaP `16.7332` edge `0.3925` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3481` n `53` status `ready` deltaP `40.5459` edge `0.027` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1383` n `53` status `ready` deltaP `37.4972` edge `0.0358` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7906` n `53` status `ready` deltaP `11.993` edge `0.281` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3325` n `36` status `ready` deltaP `19.2582` edge `0.1089` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0051` n `36` status `ready` deltaP `20.2744` edge `0.0596` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4389` n `53` status `ready` deltaP `5.6745` edge `0.1784` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
