# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T01:37:27.605518+00:00`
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

- `market_context_high->unknown_24h` score `531.8651` n `31` status `ready` deltaP `2.0833` edge `44.3082` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.2591` n `33` status `ready` deltaP `1.3904` edge `30.6895` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.8012` n `46` status `ready` deltaP `50.6944` edge `5.4788` maxDD `0.0`
- `news_risk_high->unknown_1h` score `55.7475` n `46` status `ready` deltaP `2.7597` edge `4.6426` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.0251` n `46` status `ready` deltaP `36.4583` edge `3.9257` maxDD `0.0`
- `market_context_high->equity_24h` score `29.0975` n `31` status `ready` deltaP `43.2292` edge `2.1366` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.4701` n `46` status `ready` deltaP `36.7075` edge `1.145` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `16.0006` n `33` status `ready` deltaP `43.0248` edge `1.0743` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `12.2408` n `46` status `ready` deltaP `33.868` edge `0.8332` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.9853` n `46` status `ready` deltaP `61.3678` edge `0.3439` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.3691` n `31` status `ready` deltaP `33.2325` edge `0.4829` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.0514` n `46` status `ready` deltaP `39.5456` edge `0.3729` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.2659` n `46` status `ready` deltaP `25.2121` edge `0.4337` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.6371` n `46` status `ready` deltaP `45.2219` edge `0.1731` maxDD `-0.0523`
- `news_risk_high->commodity_4h` score `4.8745` n `46` status `ready` deltaP `50.908` edge `0.0796` maxDD `-0.0221`
- `market_context_high->crypto_alt_4h` score `4.6736` n `33` status `ready` deltaP `22.7088` edge `0.2888` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9471` n `31` status `ready` deltaP `21.5893` edge `0.1404` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `2.8175` n `33` status `ready` deltaP `9.7079` edge `0.2003` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6267` n `46` status `ready` deltaP `32.9533` edge `0.0173` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.4325` n `31` status `ready` deltaP `11.9288` edge `0.1702` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
