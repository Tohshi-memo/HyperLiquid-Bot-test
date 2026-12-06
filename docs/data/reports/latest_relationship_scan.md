# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T09:22:29.154726+00:00`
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

- `market_context_high->unknown_4h` score `734.9597` n `42` status `ready` deltaP `4.1159` edge `61.2192` maxDD `0.0`
- `market_context_high->unknown_1h` score `252.6589` n `42` status `ready` deltaP `3.3219` edge `21.0414` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.924` n `42` status `ready` deltaP `72.5694` edge `5.3432` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.9359` n `42` status `ready` deltaP `67.7083` edge `4.6266` maxDD `0.0`
- `market_context_high->equity_24h` score `30.1328` n `42` status `ready` deltaP `41.3194` edge `2.2356` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `28.1596` n `42` status `ready` deltaP `55.5458` edge `1.9814` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.6306` n `42` status `ready` deltaP `50.4573` edge `1.5495` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.6255` n `53` status `ready` deltaP `35.2853` edge `1.1301` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8269` n `53` status `ready` deltaP `31.5894` edge `0.8546` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `9.9926` n `42` status `ready` deltaP `34.4494` edge `0.6954` maxDD `-3.3879`
- `market_context_high->equity_4h` score `9.574` n `42` status `ready` deltaP `40.2076` edge `0.5386` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.6847` n `42` status `ready` deltaP `45.8333` edge `0.2515` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3278` n `42` status `ready` deltaP `19.2258` edge `0.4672` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `4.7968` n `42` status `ready` deltaP `14.5994` edge `0.3502` maxDD `-1.8238`
- `news_risk_high->commodity_4h` score `3.2857` n `53` status `ready` deltaP `39.174` edge `0.0369` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.1922` n `53` status `ready` deltaP `38.7167` edge `0.0262` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8111` n `53` status `ready` deltaP `11.5439` edge `0.2857` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.4032` n `42` status `ready` deltaP `23.5409` edge `0.071` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5001` n `53` status `ready` deltaP `5.5248` edge `0.1845` maxDD `-6.039`
- `market_context_high->commodity_4h` score `1.4863` n `42` status `ready` deltaP `11.4112` edge `0.0907` maxDD `-1.0997`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
