# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T14:52:29.017824+00:00`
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

- `market_context_high->unknown_4h` score `766.0589` n `36` status `ready` deltaP `4.1159` edge `63.8108` maxDD `0.0`
- `market_context_high->unknown_1h` score `243.0519` n `36` status `ready` deltaP `2.3785` edge `20.2471` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `66.6037` n `36` status `ready` deltaP `71.7014` edge `5.0723` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.9541` n `36` status `ready` deltaP `66.6667` edge `4.4684` maxDD `0.0`
- `market_context_high->equity_24h` score `30.6548` n `36` status `ready` deltaP `41.3194` edge `2.2791` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.2726` n `36` status `ready` deltaP `55.149` edge `1.8268` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.8318` n `36` status `ready` deltaP `50.4573` edge `1.3996` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.4923` n `53` status `ready` deltaP `35.2853` edge `1.119` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5917` n `53` status `ready` deltaP `31.5894` edge `0.835` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4737` n `36` status `ready` deltaP `29.5139` edge `0.7684` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3981` n `36` status `ready` deltaP `39.4139` edge `0.4459` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7937` n `36` status `ready` deltaP `47.9167` edge `0.2467` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3836` n `36` status `ready` deltaP `19.2781` edge `0.4715` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4811` n `36` status `ready` deltaP `16.5835` edge `0.394` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3993` n `53` status `ready` deltaP `41.1557` edge `0.0272` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1359` n `53` status `ready` deltaP `37.4972` edge `0.0356` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.817` n `53` status `ready` deltaP `11.993` edge `0.2832` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3301` n `36` status `ready` deltaP `19.2582` edge `0.1087` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0123` n `36` status `ready` deltaP `20.2744` edge `0.0602` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4449` n `53` status `ready` deltaP `5.5248` edge `0.1799` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
