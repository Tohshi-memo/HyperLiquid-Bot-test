# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T22:22:27.747774+00:00`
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

- `market_context_high->unknown_24h` score `924.8034` n `33` status `ready` deltaP `3.4722` edge `77.0438` maxDD `0.0`
- `news_risk_high->unknown_4h` score `880.7394` n `39` status `ready` deltaP `5.8748` edge `73.363` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `622.3215` n `39` status `ready` deltaP `-4.2201` edge `51.898` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `227.9823` n `38` status `ready` deltaP `-2.2224` edge `19.0628` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `207.6957` n `38` status `ready` deltaP `5.468` edge `17.2907` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `11.1678` n `33` status `ready` deltaP `21.3384` edge `0.8544` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.6565` n `33` status `ready` deltaP `19.0815` edge `0.5891` maxDD `-4.5951`
- `news_risk_high->unknown_1h` score `7.2498` n `39` status `ready` deltaP `8.437` edge `0.565` maxDD `-0.7014`
- `market_context_high->equity_24h` score `3.6992` n `33` status `ready` deltaP `19.2235` edge `0.2653` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.1074` n `33` status `ready` deltaP `23.6585` edge `0.143` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `3.0123` n `33` status `ready` deltaP `33.1124` edge `0.2005` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.619` n `33` status `ready` deltaP `28.6932` edge `0.0515` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.1965` n `38` status `ready` deltaP `25.3309` edge `0.0372` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.7853` n `39` status `ready` deltaP `25.187` edge `0.0872` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.1936` n `38` status `ready` deltaP `14.5052` edge `0.0252` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0645` n `39` status `ready` deltaP `17.554` edge `0.0063` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.7656` n `38` status `ready` deltaP `10.0288` edge `0.0716` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.6961` n `39` status `ready` deltaP `14.7827` edge `-0.0064` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.3168` n `39` status `ready` deltaP `8.5444` edge `0.0168` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1588` n `39` status `ready` deltaP `7.0283` edge `-0.0008` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
