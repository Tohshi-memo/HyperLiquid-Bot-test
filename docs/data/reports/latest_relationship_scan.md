# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T02:22:27.051416+00:00`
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

- `market_context_high->unknown_24h` score `539.7563` n `31` status `ready` deltaP `2.0833` edge `44.9658` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.6119` n `33` status `ready` deltaP `1.3904` edge `30.7189` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.824` n `46` status `ready` deltaP `50.6944` edge `5.4807` maxDD `0.0`
- `news_risk_high->unknown_1h` score `55.8855` n `46` status `ready` deltaP `2.7597` edge `4.6541` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.1547` n `46` status `ready` deltaP `36.4583` edge `3.9365` maxDD `0.0`
- `market_context_high->equity_24h` score `29.0039` n `31` status `ready` deltaP `43.2292` edge `2.1288` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.3765` n `46` status `ready` deltaP `36.7075` edge `1.1372` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `16.0714` n `33` status `ready` deltaP `43.0248` edge `1.0802` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `12.3116` n `46` status `ready` deltaP `33.868` edge `0.8391` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.918` n `46` status `ready` deltaP `61.0205` edge `0.3406` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.4987` n `31` status `ready` deltaP `33.2325` edge `0.4937` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.1746` n `46` status `ready` deltaP `40.0665` edge `0.3797` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.4291` n `46` status `ready` deltaP `25.2121` edge `0.4473` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.5925` n `46` status `ready` deltaP `44.8747` edge `0.1717` maxDD `-0.0523`
- `news_risk_high->commodity_4h` score `4.9025` n `46` status `ready` deltaP `51.2128` edge `0.0799` maxDD `-0.0221`
- `market_context_high->crypto_alt_4h` score `4.8368` n `33` status `ready` deltaP `22.7088` edge `0.3024` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9026` n `31` status `ready` deltaP `21.2421` edge `0.139` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `2.7815` n `33` status `ready` deltaP `9.5582` edge `0.1983` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6523` n `46` status `ready` deltaP `33.2582` edge `0.0174` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.4222` n `31` status `ready` deltaP `28.7355` edge `0.0369` maxDD `-0.1297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
