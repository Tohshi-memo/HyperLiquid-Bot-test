# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T22:37:25.776905+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9053`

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

- `market_context_high->unknown_24h` score `923.2566` n `33` status `ready` deltaP `3.4722` edge `76.9149` maxDD `0.0`
- `news_risk_high->unknown_4h` score `884.103` n `39` status `ready` deltaP `5.8748` edge `73.6433` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `620.7747` n `39` status `ready` deltaP `-4.2201` edge `51.7691` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `231.3459` n `38` status `ready` deltaP `-2.2224` edge `19.3431` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `211.0329` n `38` status `ready` deltaP `5.468` edge `17.5688` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `11.0706` n `33` status `ready` deltaP `21.3384` edge `0.8463` maxDD `-2.2802`
- `news_risk_high->unknown_1h` score `10.587` n `39` status `ready` deltaP `8.437` edge `0.8431` maxDD `-0.7014`
- `market_context_high->crypto_major_24h` score `7.5358` n `33` status `ready` deltaP `18.9079` edge `0.5802` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.6476` n `33` status `ready` deltaP `19.2235` edge `0.261` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.1002` n `33` status `ready` deltaP `23.6585` edge `0.1424` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `2.9806` n `33` status `ready` deltaP `32.9388` edge `0.1976` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.613` n `33` status `ready` deltaP `28.6932` edge `0.051` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.1965` n `38` status `ready` deltaP `25.3309` edge `0.0372` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.7536` n `39` status `ready` deltaP `25.0134` edge `0.0843` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.1804` n `38` status `ready` deltaP `14.3555` edge `0.0251` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0645` n `39` status `ready` deltaP `17.554` edge `0.0063` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.753` n `38` status `ready` deltaP `9.8764` edge `0.071` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.6901` n `39` status `ready` deltaP `14.7827` edge `-0.0069` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.3042` n `39` status `ready` deltaP `8.392` edge `0.0162` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1588` n `39` status `ready` deltaP `7.0283` edge `-0.0008` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
