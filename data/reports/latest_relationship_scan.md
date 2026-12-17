# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T01:22:42.250521+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8966`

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

- `news_risk_high->unknown_4h` score `790.508` n `39` status `ready` deltaP `4.1979` edge `65.8549` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `329.9026` n `39` status `ready` deltaP `-2.8312` edge `27.5205` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `237.7272` n `33` status `ready` deltaP `8.8599` edge `19.7578` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.49` n `33` status `ready` deltaP `3.2617` edge `16.3716` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.174` n `39` status `ready` deltaP `39.2495` edge `0.2997` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.8443` n `33` status `ready` deltaP `27.368` edge `0.0776` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.7722` n `39` status `ready` deltaP `22.0998` edge `0.0345` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2925` n `33` status `ready` deltaP `17.4474` edge `0.0897` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1912` n `39` status `ready` deltaP `19.0784` edge `0.0067` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0534` n `33` status `ready` deltaP `18.3134` edge `0.0354` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.8148` n `33` status `ready` deltaP `13.9413` edge `0.0409` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.422` n `39` status `ready` deltaP `10.2213` edge `0.0191` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3745` n `39` status `ready` deltaP `10.0223` edge `0.0069` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1426` n `33` status `ready` deltaP `10.4537` edge `-0.0047` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.0693` n `33` status `ready` deltaP `0.7667` edge `0.0282` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3811` n `33` status `ready` deltaP `-0.4673` edge `0.0073` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5343` n `39` status `ready` deltaP `-7.3277` edge `0.0031` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.6125` n `33` status `ready` deltaP `-3.6473` edge `0.0012` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.621` n `39` status `ready` deltaP `-6.2798` edge `0.0009` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.8339` n `39` status `ready` deltaP `-2.948` edge `-0.0019` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
