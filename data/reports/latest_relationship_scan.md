# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T17:52:30.707927+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10388`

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

- `market_context_high->unknown_24h` score `910.1118` n `33` status `ready` deltaP `2.2569` edge `75.8276` maxDD `0.0`
- `market_context_high->unknown_4h` score `289.8544` n `38` status `ready` deltaP `3.7708` edge `24.1399` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `114.8303` n `41` status `ready` deltaP `4.5092` edge `9.5545` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.1236` n `41` status `ready` deltaP `48.0903` edge `5.4397` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.1727` n `41` status `ready` deltaP `36.4583` edge `3.938` maxDD `0.0`
- `market_context_high->equity_24h` score `27.8841` n `33` status `ready` deltaP `40.4514` edge `2.054` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.1011` n `41` status `ready` deltaP `33.1343` edge `0.9714` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `12.2531` n `38` status `ready` deltaP `30.3995` edge `0.86` maxDD `-1.9922`
- `market_context_high->crypto_alt_24h` score `11.7879` n `33` status `ready` deltaP `33.428` edge `0.7665` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `10.6186` n `41` status `ready` deltaP `29.1158` edge `0.7297` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.7542` n `41` status `ready` deltaP `48.0056` edge `0.4584` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.386` n `41` status `ready` deltaP `58.1513` edge `0.3154` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `5.4006` n `38` status `ready` deltaP `26.9657` edge `0.321` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.1182` n `41` status `ready` deltaP `53.3536` edge `0.0836` maxDD `-0.0221`
- `news_risk_high->crypto_alt_4h` score `5.0184` n `41` status `ready` deltaP `23.6281` edge `0.3403` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.784` n `41` status `ready` deltaP `38.5332` edge `0.1466` maxDD `-0.0523`
- `market_context_high->fx_24h` score `2.8459` n `33` status `ready` deltaP `34.6118` edge `0.0436` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.7735` n `41` status `ready` deltaP `34.9086` edge `0.0165` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.4228` n `33` status `ready` deltaP `16.7298` edge `0.1291` maxDD `-0.432`
- `market_context_high->crypto_major_24h` score `2.1701` n `33` status `ready` deltaP `14.757` edge `0.3291` maxDD `-16.7312`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
