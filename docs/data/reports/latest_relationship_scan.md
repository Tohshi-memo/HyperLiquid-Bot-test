# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T00:22:29.175259+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5857`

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

- `news_risk_high->crypto_major_24h` score `90.8925` n `37` status `ready` deltaP `48.2686` edge `7.494` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.5248` n `37` status `ready` deltaP `54.3919` edge `6.0616` maxDD `-2.7717`
- `market_context_high->crypto_major_24h` score `61.2566` n `30` status `ready` deltaP `67.1875` edge `4.6568` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.6872` n `30` status `ready` deltaP `62.5` edge `4.1406` maxDD `0.0`
- `market_context_high->equity_24h` score `30.3224` n `30` status `ready` deltaP `41.3194` edge `2.2514` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.7798` n `30` status `ready` deltaP `53.9838` edge `1.7935` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.163` n `30` status `ready` deltaP `50.4573` edge `1.4272` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.378` n `37` status `ready` deltaP `41.3194` edge `1.4227` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.0991` n `53` status `ready` deltaP `34.6756` edge `1.0903` maxDD `-3.3902`
- `market_context_high->commodity_24h` score `13.9009` n `30` status `ready` deltaP `38.5069` edge `0.9469` maxDD `-1.6164`
- `news_risk_high->crypto_alt_4h` score `11.2989` n `53` status `ready` deltaP `31.5894` edge `0.8106` maxDD `-3.0365`
- `market_context_high->equity_4h` score `7.4354` n `30` status `ready` deltaP `38.1504` edge `0.3741` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7253` n `30` status `ready` deltaP `47.9167` edge `0.241` maxDD `0.0`
- `news_risk_high->index_24h` score `4.6725` n `37` status `ready` deltaP `39.8086` edge `0.1382` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.5158` n `37` status `ready` deltaP `35.9375` edge `0.0534` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `3.3372` n `30` status `ready` deltaP `14.9401` edge `0.3963` maxDD `-2.7775`
- `news_risk_high->fx_4h` score `3.2701` n `53` status `ready` deltaP `39.6313` edge `0.0266` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.2611` n `53` status `ready` deltaP `38.7167` edge `0.0379` maxDD `-0.2737`
- `market_context_high->crypto_alt_1h` score `3.1477` n `30` status `ready` deltaP `15.8782` edge `0.3455` maxDD `-1.8238`
- `news_risk_high->crypto_major_1h` score `2.7391` n `53` status `ready` deltaP `11.5439` edge `0.2797` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
