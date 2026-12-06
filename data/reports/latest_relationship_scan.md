# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T16:07:26.283333+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5812`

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

- `market_context_high->unknown_4h` score `764.6741` n `36` status `ready` deltaP `4.1159` edge `63.6954` maxDD `0.0`
- `market_context_high->unknown_1h` score `234.1143` n `36` status `ready` deltaP `2.3785` edge `19.5023` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `65.4471` n `36` status `ready` deltaP `70.8333` edge `4.9817` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `57.9019` n `36` status `ready` deltaP `65.7986` edge `4.3865` maxDD `0.0`
- `market_context_high->equity_24h` score `30.596` n `36` status `ready` deltaP `41.3194` edge `2.2742` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.119` n `36` status `ready` deltaP `55.149` edge `1.814` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.7118` n `36` status `ready` deltaP `50.4573` edge `1.3896` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.3387` n `53` status `ready` deltaP `35.2853` edge `1.1062` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4717` n `53` status `ready` deltaP `31.5894` edge `0.825` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4737` n `36` status `ready` deltaP `29.5139` edge `0.7684` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3549` n `36` status `ready` deltaP `39.4139` edge `0.4423` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8021` n `36` status `ready` deltaP `47.9167` edge `0.2474` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3428` n `36` status `ready` deltaP `19.2781` edge `0.4681` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4655` n `36` status `ready` deltaP `16.7332` edge `0.3917` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3347` n `53` status `ready` deltaP `40.3935` edge `0.0269` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1383` n `53` status `ready` deltaP `37.4972` edge `0.0358` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7762` n `53` status `ready` deltaP `11.993` edge `0.2798` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3325` n `36` status `ready` deltaP `19.2582` edge `0.1089` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0039` n `36` status `ready` deltaP `20.2744` edge `0.0595` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4293` n `53` status `ready` deltaP `5.6745` edge `0.1776` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
