# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T23:07:40.224192+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8981`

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

- `market_context_high->unknown_24h` score `915.7866` n `33` status `ready` deltaP `3.4722` edge `76.2924` maxDD `0.0`
- `news_risk_high->unknown_4h` score `885.6354` n `39` status `ready` deltaP `5.8748` edge `73.771` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `613.3047` n `39` status `ready` deltaP `-4.2201` edge `51.1466` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `232.8783` n `38` status `ready` deltaP `-2.2224` edge `19.4708` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `211.2261` n `38` status `ready` deltaP `5.3183` edge `17.5859` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `10.8942` n `33` status `ready` deltaP `21.3384` edge `0.8316` maxDD `-2.2802`
- `news_risk_high->unknown_1h` score `10.7802` n `39` status `ready` deltaP `8.2873` edge `0.8602` maxDD `-0.7014`
- `market_context_high->crypto_major_24h` score `7.316` n `33` status `ready` deltaP `18.5606` edge `0.5642` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.5576` n `33` status `ready` deltaP `19.2235` edge `0.2535` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.087` n `33` status `ready` deltaP `23.6585` edge `0.1413` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `2.9189` n `33` status `ready` deltaP `32.5916` edge `0.192` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.6034` n `33` status `ready` deltaP `28.6932` edge `0.0502` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2253` n `38` status `ready` deltaP `25.4806` edge `0.0386` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.6919` n `39` status `ready` deltaP `24.6662` edge `0.0787` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.1648` n `38` status `ready` deltaP `14.2058` edge `0.0248` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0669` n `39` status `ready` deltaP `17.554` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.7262` n `38` status `ready` deltaP `9.5715` edge `0.0696` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.6769` n `39` status `ready` deltaP `14.7827` edge `-0.008` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.2774` n `39` status `ready` deltaP `8.0871` edge `0.0148` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1557` n `39` status `ready` deltaP `7.0283` edge `-0.0012` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
