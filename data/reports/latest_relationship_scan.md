# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T13:22:26.941562+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9943`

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

- `market_context_high->unknown_24h` score `406.4474` n `31` status `ready` deltaP `2.253` edge `33.8556` maxDD `0.0`
- `market_context_high->unknown_4h` score `325.6827` n `33` status `ready` deltaP `2.0002` edge `27.1374` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.097` n `49` status `ready` deltaP `45.0041` edge `5.5697` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `54.8979` n `49` status `ready` deltaP `37.6083` edge `4.3241` maxDD `0.0`
- `market_context_high->equity_24h` score `30.3639` n `31` status `ready` deltaP `45.7539` edge `2.2253` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.728` n `33` status `ready` deltaP `46.9882` edge `1.3585` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `17.1252` n `49` status `ready` deltaP `39.6315` edge `1.1801` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `16.1963` n `31` status `ready` deltaP `34.3825` edge `1.1275` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `13.8901` n `49` status `ready` deltaP `32.6406` edge `0.9934` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.1659` n `49` status `ready` deltaP `29.5918` edge `0.7295` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `8.7964` n `49` status `ready` deltaP `61.3907` edge `0.328` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `8.3304` n `33` status `ready` deltaP `25.7576` edge `0.5732` maxDD `-2.0577`
- `market_context_high->crypto_major_24h` score `7.1129` n `31` status `ready` deltaP `15.6426` edge `0.7351` maxDD `-16.7312`
- `news_risk_high->index_24h` score `5.4648` n `49` status `ready` deltaP `44.523` edge `0.1728` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.3057` n `49` status `ready` deltaP `33.9547` edge `0.2647` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.1144` n `49` status `ready` deltaP `44.4033` edge `0.0658` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `4.077` n `33` status `ready` deltaP `13.0013` edge `0.2833` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4808` n `31` status `ready` deltaP `26.8798` edge `0.1496` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4611` n `49` status `ready` deltaP `30.9887` edge `0.0166` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.4154` n `49` status `ready` deltaP `9.5381` edge `0.2661` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
