# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T19:22:27.667102+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10458`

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

- `market_context_high->unknown_24h` score `917.031` n `33` status `ready` deltaP `2.2569` edge `76.4042` maxDD `0.0`
- `market_context_high->unknown_4h` score `263.6559` n `44` status `ready` deltaP `4.1297` edge `21.9543` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `141.4562` n `35` status `ready` deltaP `3.704` edge `11.7787` maxDD `-0.5632`
- `news_risk_high->unknown_24h` score `71.2962` n `35` status `ready` deltaP `2.2569` edge `5.9263` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `69.5856` n `35` status `ready` deltaP `48.0903` edge `5.4782` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `49.8372` n `35` status `ready` deltaP `37.5` edge `3.9031` maxDD `0.0`
- `market_context_high->equity_24h` score `28.0497` n `33` status `ready` deltaP `40.4514` edge `2.0678` maxDD `0.0`
- `news_risk_high->equity_24h` score `13.2759` n `35` status `ready` deltaP `31.88` edge `0.911` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.8023` n `35` status `ready` deltaP `35.2177` edge `0.871` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `12.5445` n `33` status `ready` deltaP `34.4697` edge `0.8226` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.5066` n `35` status `ready` deltaP `44.8661` edge `0.4587` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.373` n `35` status `ready` deltaP `57.7332` edge `0.3171` maxDD `-0.0059`
- `market_context_high->crypto_major_4h` score `7.5486` n `44` status `ready` deltaP `19.3736` edge `0.6247` maxDD `-6.6512`
- `news_risk_high->commodity_4h` score `5.048` n `35` status `ready` deltaP `52.2518` edge `0.0851` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8651` n `35` status `ready` deltaP `39.1568` edge `0.1492` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.3242` n `44` status `ready` deltaP `21.3553` edge `0.2687` maxDD `-2.0577`
- `news_risk_high->crypto_major_1h` score `3.664` n `35` status `ready` deltaP `16.4756` edge `0.2933` maxDD `-5.8243`
- `market_context_high->fx_24h` score `2.9377` n `33` status `ready` deltaP `35.6534` edge `0.0443` maxDD `-0.3081`
- `market_context_high->crypto_major_24h` score `2.7701` n `33` status `ready` deltaP `14.757` edge `0.3791` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `2.6613` n `35` status `ready` deltaP `20.0566` edge `0.2871` maxDD `-3.0365`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
