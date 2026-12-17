# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T22:52:32.399552+00:00`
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

- `market_context_high->unknown_24h` score `921.6822` n `33` status `ready` deltaP `3.4722` edge `76.7837` maxDD `0.0`
- `news_risk_high->unknown_4h` score `884.0214` n `39` status `ready` deltaP `5.8748` edge `73.6365` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `619.2003` n `39` status `ready` deltaP `-4.2201` edge `51.6379` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `231.2643` n `38` status `ready` deltaP `-2.2224` edge `19.3363` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `210.9981` n `38` status `ready` deltaP `5.3183` edge `17.5669` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `10.9782` n `33` status `ready` deltaP `21.3384` edge `0.8386` maxDD `-2.2802`
- `news_risk_high->unknown_1h` score `10.5522` n `39` status `ready` deltaP `8.2873` edge `0.8412` maxDD `-0.7014`
- `market_context_high->crypto_major_24h` score `7.4187` n `33` status `ready` deltaP `18.7342` edge `0.5716` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.5984` n `33` status `ready` deltaP `19.2235` edge `0.2569` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.0942` n `33` status `ready` deltaP `23.6585` edge `0.1419` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `2.9498` n `33` status `ready` deltaP `32.7652` edge `0.1948` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.607` n `33` status `ready` deltaP `28.6932` edge `0.0505` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2157` n `38` status `ready` deltaP `25.4806` edge `0.0378` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.7227` n `39` status `ready` deltaP `24.8398` edge `0.0815` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.166` n `38` status `ready` deltaP `14.2058` edge `0.0249` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0657` n `39` status `ready` deltaP `17.554` edge `0.0064` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.7388` n `38` status `ready` deltaP `9.724` edge `0.0702` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.6841` n `39` status `ready` deltaP `14.7827` edge `-0.0074` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.2901` n `39` status `ready` deltaP `8.2396` edge `0.0154` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.158` n `39` status `ready` deltaP `7.0283` edge `-0.0009` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
