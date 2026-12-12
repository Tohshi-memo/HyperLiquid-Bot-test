# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T03:07:41.461940+00:00`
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

- `market_context_high->unknown_24h` score `555.3863` n `31` status `ready` deltaP `2.0833` edge `46.2683` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.6047` n `33` status `ready` deltaP `1.3904` edge `30.7183` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.8864` n `46` status `ready` deltaP `50.6944` edge `5.4859` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.3114` n `46` status `ready` deltaP `3.0591` edge `4.6876` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.2447` n `46` status `ready` deltaP `36.4583` edge `3.944` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8803` n `31` status `ready` deltaP `43.2292` edge `2.1185` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.2529` n `46` status `ready` deltaP `36.7075` edge `1.1269` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `16.1626` n `33` status `ready` deltaP `43.0248` edge `1.0878` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `12.4028` n `46` status `ready` deltaP `33.868` edge `0.8467` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.8271` n `46` status `ready` deltaP `60.4997` edge `0.3365` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.5887` n `31` status `ready` deltaP `33.2325` edge `0.5012` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.2919` n `46` status `ready` deltaP `40.5873` edge `0.386` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.5999` n `46` status `ready` deltaP `25.517` edge `0.4595` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.5305` n `46` status `ready` deltaP `44.3539` edge `0.17` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.0076` n `33` status `ready` deltaP `23.0137` edge `0.3146` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.9305` n `46` status `ready` deltaP `51.5177` edge `0.0802` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.8607` n `33` status `ready` deltaP `10.0073` edge `0.2019` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.8405` n `31` status `ready` deltaP `20.7213` edge `0.1373` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.6523` n `46` status `ready` deltaP `33.2582` edge `0.0174` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.4746` n `31` status `ready` deltaP `29.2563` edge `0.0378` maxDD `-0.1297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
