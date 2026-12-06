# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T09:37:30.437543+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `56`

- Symbol pattern count: `5263`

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

- `market_context_high->unknown_4h` score `713.6105` n `41` status `ready` deltaP `4.1159` edge `59.4401` maxDD `0.0`
- `market_context_high->unknown_1h` score `237.1792` n `41` status `ready` deltaP `3.2058` edge `19.7522` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.8688` n `41` status `ready` deltaP `72.5694` edge `5.3386` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `61.0979` n `41` status `ready` deltaP `67.7083` edge `4.6401` maxDD `0.0`
- `market_context_high->equity_24h` score `30.278` n `41` status `ready` deltaP `41.3194` edge `2.2477` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `28.0361` n `41` status `ready` deltaP `55.4878` edge `1.9715` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.5106` n `41` status `ready` deltaP `50.4573` edge `1.5395` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.6483` n `53` status `ready` deltaP `35.2853` edge `1.132` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8341` n `53` status `ready` deltaP `31.5894` edge `0.8552` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.0592` n `41` status `ready` deltaP `33.7525` edge `0.7056` maxDD `-3.3879`
- `market_context_high->equity_4h` score `9.4687` n `41` status `ready` deltaP `40.0915` edge `0.5306` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.6866` n `41` status `ready` deltaP `46.0069` edge `0.2505` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.6549` n `41` status `ready` deltaP `20.6441` edge `0.485` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.1324` n `41` status `ready` deltaP `15.9595` edge `0.3691` maxDD `-1.8238`
- `news_risk_high->commodity_4h` score `3.2723` n `53` status `ready` deltaP `39.0216` edge `0.0368` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.1922` n `53` status `ready` deltaP `38.7167` edge `0.0262` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7811` n `53` status `ready` deltaP `11.3942` edge `0.2842` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.3604` n `41` status `ready` deltaP `23.1708` edge `0.0699` maxDD `-0.214`
- `market_context_high->commodity_4h` score `1.6168` n `41` status `ready` deltaP `12.6525` edge `0.0933` maxDD `-1.0997`
- `news_risk_high->crypto_alt_1h` score `1.4666` n `53` status `ready` deltaP `5.3751` edge `0.1827` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
