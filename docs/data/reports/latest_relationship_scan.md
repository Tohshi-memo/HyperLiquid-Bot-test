# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T13:52:26.192352+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5735`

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

- `market_context_high->unknown_4h` score `767.7737` n `36` status `ready` deltaP `4.1159` edge `63.9537` maxDD `0.0`
- `market_context_high->unknown_1h` score `266.2754` n `36` status `ready` deltaP `2.5282` edge `22.1814` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.2797` n `36` status `ready` deltaP `72.3958` edge `5.124` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.5893` n `36` status `ready` deltaP `67.3611` edge `4.5167` maxDD `0.0`
- `market_context_high->equity_24h` score `30.6884` n `36` status `ready` deltaP `41.3194` edge `2.2819` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.3338` n `36` status `ready` deltaP `55.149` edge `1.8319` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.9038` n `36` status `ready` deltaP `50.4573` edge `1.4056` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.5535` n `53` status `ready` deltaP `35.2853` edge `1.1241` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6637` n `53` status `ready` deltaP `31.5894` edge `0.841` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4785` n `36` status `ready` deltaP `29.5139` edge `0.7688` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.4293` n `36` status `ready` deltaP `39.4139` edge `0.4485` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7829` n `36` status `ready` deltaP `47.9167` edge `0.2458` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3213` n `36` status `ready` deltaP `18.9787` edge `0.4683` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4428` n `36` status `ready` deltaP `16.2841` edge `0.3928` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.3859` n `53` status `ready` deltaP `41.0033` edge `0.0271` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1347` n `53` status `ready` deltaP `37.4972` edge `0.0355` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7546` n `53` status `ready` deltaP `11.6936` edge `0.28` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3289` n `36` status `ready` deltaP `19.2582` edge `0.1086` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0183` n `36` status `ready` deltaP `20.2744` edge `0.0607` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4066` n `53` status `ready` deltaP `5.2254` edge `0.1787` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
