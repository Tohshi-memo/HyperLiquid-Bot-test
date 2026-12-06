# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T23:22:23.499029+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5851`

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

- `market_context_high->unknown_4h` score `435.2669` n `34` status `ready` deltaP `4.1159` edge `36.2448` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `88.8514` n `33` status `ready` deltaP `45.9754` edge `7.3392` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.5854` n `33` status `ready` deltaP `53.4091` edge `6.0732` maxDD `-2.7717`
- `market_context_high->crypto_major_24h` score `60.1166` n `34` status `ready` deltaP `67.1875` edge `4.5618` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `53.7776` n `34` status `ready` deltaP `62.5` edge `4.0648` maxDD `0.0`
- `market_context_high->unknown_1h` score `36.7493` n `34` status `ready` deltaP `2.2014` edge `3.0564` maxDD `-0.3575`
- `market_context_high->equity_24h` score `30.2168` n `34` status `ready` deltaP `41.3194` edge `2.2426` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.9548` n `34` status `ready` deltaP `53.7661` edge `1.7262` maxDD `-0.0727`
- `news_risk_high->equity_24h` score `20.444` n `33` status `ready` deltaP `41.3194` edge `1.4282` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `19.9154` n `34` status `ready` deltaP `49.8476` edge `1.3273` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.9435` n `53` status `ready` deltaP `34.0658` edge `1.0814` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2069` n `53` status `ready` deltaP `30.9797` edge `0.807` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `11.0945` n `34` status `ready` deltaP `29.0951` edge `0.8071` maxDD `-2.7889`
- `market_context_high->equity_4h` score `7.7098` n `34` status `ready` deltaP `38.3249` edge `0.3958` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7889` n `34` status `ready` deltaP `47.9167` edge `0.2463` maxDD `0.0`
- `news_risk_high->index_24h` score `4.4451` n `33` status `ready` deltaP `38.8258` edge `0.1258` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.449` n `33` status `ready` deltaP `36.6319` edge `0.0432` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `3.4017` n `34` status `ready` deltaP `16.8545` edge `0.3918` maxDD `-2.7775`
- `news_risk_high->fx_4h` score `3.2725` n `53` status `ready` deltaP `39.6313` edge `0.0268` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1811` n `53` status `ready` deltaP `38.1069` edge `0.0353` maxDD `-0.2737`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
