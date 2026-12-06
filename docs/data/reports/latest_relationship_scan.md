# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T15:07:23.827902+00:00`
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

- `market_context_high->unknown_4h` score `766.4393` n `36` status `ready` deltaP `4.1159` edge `63.8425` maxDD `0.0`
- `market_context_high->unknown_1h` score `243.0783` n `36` status `ready` deltaP `2.3785` edge `20.2493` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `66.4074` n `36` status `ready` deltaP `71.5278` edge `5.0571` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.771` n `36` status `ready` deltaP `66.4931` edge `4.4543` maxDD `0.0`
- `market_context_high->equity_24h` score `30.65` n `36` status `ready` deltaP `41.3194` edge `2.2787` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.269` n `36` status `ready` deltaP `55.149` edge `1.8265` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.8222` n `36` status `ready` deltaP `50.4573` edge `1.3988` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.4887` n `53` status `ready` deltaP `35.2853` edge `1.1187` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5821` n `53` status `ready` deltaP `31.5894` edge `0.8342` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4737` n `36` status `ready` deltaP `29.5139` edge `0.7684` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3909` n `36` status `ready` deltaP `39.4139` edge `0.4453` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7961` n `36` status `ready` deltaP `47.9167` edge `0.2469` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3848` n `36` status `ready` deltaP `19.2781` edge `0.4716` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4991` n `36` status `ready` deltaP `16.7332` edge `0.3945` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3859` n `53` status `ready` deltaP `41.0033` edge `0.0271` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1359` n `53` status `ready` deltaP `37.4972` edge `0.0356` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8182` n `53` status `ready` deltaP `11.993` edge `0.2833` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3301` n `36` status `ready` deltaP `19.2582` edge `0.1087` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0111` n `36` status `ready` deltaP `20.2744` edge `0.0601` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4629` n `53` status `ready` deltaP `5.6745` edge `0.1804` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
