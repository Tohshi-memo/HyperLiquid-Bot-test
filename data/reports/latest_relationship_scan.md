# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T01:52:27.671655+00:00`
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

- `market_context_high->unknown_24h` score `536.9195` n `31` status `ready` deltaP `2.0833` edge `44.7294` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.3599` n `33` status `ready` deltaP `1.3904` edge `30.6979` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.7789` n `46` status `ready` deltaP `50.5208` edge `5.4781` maxDD `0.0`
- `news_risk_high->unknown_1h` score `55.8507` n `46` status `ready` deltaP `2.7597` edge `4.6512` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.0503` n `46` status `ready` deltaP `36.4583` edge `3.9278` maxDD `0.0`
- `market_context_high->equity_24h` score `29.0651` n `31` status `ready` deltaP `43.2292` edge `2.1339` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.4377` n `46` status `ready` deltaP `36.7075` edge `1.1423` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `16.0186` n `33` status `ready` deltaP `43.0248` edge `1.0758` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `12.2588` n `46` status `ready` deltaP `33.868` edge `0.8347` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.9595` n `46` status `ready` deltaP `61.1942` edge `0.3429` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.3943` n `31` status `ready` deltaP `33.2325` edge `0.485` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.0928` n `46` status `ready` deltaP `39.7192` edge `0.3752` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.3139` n `46` status `ready` deltaP `25.2121` edge `0.4377` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.6172` n `46` status `ready` deltaP `45.0483` edge `0.1726` maxDD `-0.0523`
- `news_risk_high->commodity_4h` score `4.8879` n `46` status `ready` deltaP `51.0604` edge `0.0797` maxDD `-0.0221`
- `market_context_high->crypto_alt_4h` score `4.7216` n `33` status `ready` deltaP `22.7088` edge `0.2928` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9273` n `31` status `ready` deltaP `21.4157` edge `0.1399` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `2.7875` n `33` status `ready` deltaP `9.5582` edge `0.1988` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6389` n `46` status `ready` deltaP `33.1058` edge `0.0173` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.4066` n `31` status `ready` deltaP `11.7552` edge `0.1692` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
