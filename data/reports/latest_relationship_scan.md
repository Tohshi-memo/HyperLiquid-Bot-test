# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T20:07:27.176316+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5955`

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

- `market_context_high->unknown_4h` score `732.6939` n `36` status `ready` deltaP `3.9634` edge `61.0314` maxDD `0.0`
- `market_context_high->unknown_1h` score `233.369` n `36` status `ready` deltaP `2.5282` edge `19.4392` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `62.2272` n `36` status `ready` deltaP `68.0556` edge `4.7319` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `55.2821` n `36` status `ready` deltaP `63.0208` edge `4.1867` maxDD `0.0`
- `market_context_high->equity_24h` score `30.524` n `36` status `ready` deltaP `41.3194` edge `2.2682` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.4229` n `36` status `ready` deltaP `53.1673` edge `1.7692` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.206` n `36` status `ready` deltaP `49.0854` edge `1.3566` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.6426` n `53` status `ready` deltaP `33.3036` edge `1.0614` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9659` n `53` status `ready` deltaP `30.2175` edge `0.792` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.1394` n `36` status `ready` deltaP `26.9098` edge `0.7579` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.894` n `36` status `ready` deltaP `37.4322` edge `0.4171` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8345` n `36` status `ready` deltaP `47.9167` edge `0.2501` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2877` n `36` status `ready` deltaP `18.829` edge `0.4665` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4931` n `36` status `ready` deltaP `16.7332` edge `0.394` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2592` n `53` status `ready` deltaP `39.4789` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1823` n `53` status `ready` deltaP `38.1069` edge `0.0354` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7211` n `53` status `ready` deltaP `11.5439` edge `0.2782` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3765` n `36` status `ready` deltaP `19.8679` edge `0.1085` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.7801` n `36` status `ready` deltaP `17.9878` edge `0.0561` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4569` n `53` status `ready` deltaP `5.6745` edge `0.1799` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
