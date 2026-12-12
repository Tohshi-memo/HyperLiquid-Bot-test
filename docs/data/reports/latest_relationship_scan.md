# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T02:07:41.075440+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9052`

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

- `market_context_high->unknown_24h` score `534.6899` n `31` status `ready` deltaP `2.0833` edge `44.5436` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.4451` n `33` status `ready` deltaP `1.3904` edge `30.705` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.7801` n `46` status `ready` deltaP `50.5208` edge `5.4782` maxDD `0.0`
- `news_risk_high->unknown_1h` score `55.8639` n `46` status `ready` deltaP `2.7597` edge `4.6523` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.0947` n `46` status `ready` deltaP `36.4583` edge `3.9315` maxDD `0.0`
- `market_context_high->equity_24h` score `29.0363` n `31` status `ready` deltaP `43.2292` edge `2.1315` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.4089` n `46` status `ready` deltaP `36.7075` edge `1.1399` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `16.0378` n `33` status `ready` deltaP `43.0248` edge `1.0774` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `12.278` n `46` status `ready` deltaP `33.868` edge `0.8363` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.9451` n `46` status `ready` deltaP `61.1942` edge `0.3417` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.4387` n `31` status `ready` deltaP `33.2325` edge `0.4887` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.1331` n `46` status `ready` deltaP `39.8928` edge `0.3774` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.3703` n `46` status `ready` deltaP `25.2121` edge `0.4424` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.6124` n `46` status `ready` deltaP `45.0483` edge `0.1722` maxDD `-0.0523`
- `news_risk_high->commodity_4h` score `4.8879` n `46` status `ready` deltaP `51.0604` edge `0.0797` maxDD `-0.0221`
- `market_context_high->crypto_alt_4h` score `4.778` n `33` status `ready` deltaP `22.7088` edge `0.2975` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9225` n `31` status `ready` deltaP `21.4157` edge `0.1395` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `2.7624` n `33` status `ready` deltaP `9.4085` edge `0.1977` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6511` n `46` status `ready` deltaP `33.2582` edge `0.0173` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.4047` n `31` status `ready` deltaP `28.5619` edge `0.0366` maxDD `-0.1297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
