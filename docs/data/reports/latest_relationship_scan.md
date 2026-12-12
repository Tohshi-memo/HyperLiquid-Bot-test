# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T20:07:30.183242+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10554`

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

- `market_context_high->unknown_24h` score `922.7034` n `33` status `ready` deltaP `2.2569` edge `76.8769` maxDD `0.0`
- `market_context_high->unknown_4h` score `236.8043` n `47` status `ready` deltaP `4.2747` edge `19.7157` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `160.4837` n `34` status `ready` deltaP `3.4519` edge `13.366` maxDD `-0.5632`
- `news_risk_high->unknown_24h` score `111.9222` n `34` status `ready` deltaP `2.2569` edge `9.3118` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `69.4056` n `34` status `ready` deltaP `48.0903` edge `5.4632` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `49.6627` n `34` status `ready` deltaP `37.6736` edge `3.8874` maxDD `0.0`
- `market_context_high->equity_24h` score `28.1421` n `33` status `ready` deltaP `40.4514` edge `2.0755` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `13.112` n `34` status `ready` deltaP `35.339` edge `0.896` maxDD `-2.1139`
- `news_risk_high->equity_24h` score `13.0073` n `34` status `ready` deltaP `31.6279` edge `0.8903` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `12.9136` n `33` status `ready` deltaP `34.6433` edge `0.8522` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.4858` n `34` status `ready` deltaP `44.5465` edge `0.4591` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.365` n `34` status `ready` deltaP `57.6491` edge `0.317` maxDD `-0.0059`
- `market_context_high->crypto_major_4h` score `5.7146` n `47` status `ready` deltaP `15.1888` edge `0.5372` maxDD `-8.646`
- `news_risk_high->commodity_4h` score `5.0425` n `34` status `ready` deltaP `52.1521` edge `0.0853` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8861` n `34` status `ready` deltaP `39.4199` edge `0.1492` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.063` n `47` status `ready` deltaP `21.1209` edge `0.2485` maxDD `-2.0577`
- `news_risk_high->crypto_major_1h` score `3.4509` n `34` status `ready` deltaP `15.5513` edge `0.2817` maxDD `-5.8243`
- `market_context_high->crypto_major_24h` score `3.1361` n `33` status `ready` deltaP `14.757` edge `0.4096` maxDD `-16.7312`
- `market_context_high->fx_24h` score `2.9841` n `33` status `ready` deltaP `36.1743` edge `0.0447` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.5591` n `33` status `ready` deltaP `18.1187` edge `0.1312` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
