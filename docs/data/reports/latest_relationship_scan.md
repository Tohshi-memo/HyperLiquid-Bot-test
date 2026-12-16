# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T16:37:40.850912+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9119`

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

- `news_risk_high->unknown_4h` score `785.5147` n `39` status `ready` deltaP `3.1309` edge `65.4459` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `256.7299` n `32` status `ready` deltaP `10.8232` edge `21.322` maxDD `0.0`
- `market_context_high->unknown_1h` score `196.6485` n `33` status `ready` deltaP `2.8126` edge `16.3878` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `89.4591` n `39` status `ready` deltaP `-2.8312` edge `7.4835` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.6258` n `39` status `ready` deltaP `40.812` edge `0.3472` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.1297` n `33` status `ready` deltaP `28.4159` edge `0.0944` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.989` n `39` status `ready` deltaP `23.6242` edge `0.0424` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.4736` n `32` status `ready` deltaP `19.9695` edge `0.0961` maxDD `-0.8915`
- `market_context_high->metal_4h` score `1.165` n `32` status `ready` deltaP `17.4543` edge `0.0586` maxDD `-0.3818`
- `news_risk_high->fx_4h` score `1.1596` n `39` status `ready` deltaP `18.7735` edge `0.0061` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1368` n `33` status `ready` deltaP `19.511` edge `0.0381` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.705` n `39` status `ready` deltaP `13.8798` edge `0.031` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.5272` n `39` status `ready` deltaP `12.2678` edge `0.0115` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.3137` n `33` status `ready` deltaP `2.7128` edge `0.0472` maxDD `-0.798`
- `market_context_high->fx_4h` score `0.0542` n `32` status `ready` deltaP `8.9177` edge `-0.0058` maxDD `-0.4031`
- `market_context_high->metal_1h` score `-0.2284` n `33` status `ready` deltaP `1.7782` edge `0.0119` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.3393` n `39` status `ready` deltaP `12.9925` edge `0.047` maxDD `-10.1694`
- `market_context_high->equity_4h` score `-0.3861` n `32` status `ready` deltaP `-11.814` edge `0.1063` maxDD `-1.4961`
- `news_risk_high->commodity_1h` score `-0.451` n `39` status `ready` deltaP `-6.1301` edge `0.0058` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5019` n `33` status `ready` deltaP `-1.8509` edge `0.0034` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
