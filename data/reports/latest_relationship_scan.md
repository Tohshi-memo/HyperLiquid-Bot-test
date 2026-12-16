# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T18:37:31.780136+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9176`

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

- `news_risk_high->unknown_4h` score `786.9166` n `39` status `ready` deltaP `4.3504` edge `65.5546` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `234.1358` n `33` status `ready` deltaP `9.0124` edge `19.4575` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.9904` n `33` status `ready` deltaP `2.9623` edge `16.4153` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `102.0514` n `39` status `ready` deltaP `-2.8312` edge `8.5329` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.5509` n `39` status `ready` deltaP `40.812` edge `0.3376` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0433` n `33` status `ready` deltaP `28.1165` edge `0.0892` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.1584` n `39` status `ready` deltaP `24.6912` edge `0.0494` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5496` n `33` status `ready` deltaP `20.801` edge `0.1003` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1998` n `39` status `ready` deltaP `19.2308` edge `0.0064` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1251` n `33` status `ready` deltaP `19.3613` edge `0.0376` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0658` n `33` status `ready` deltaP `16.5327` edge `0.0558` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.679` n `39` status `ready` deltaP `13.5749` edge `0.0297` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4921` n `39` status `ready` deltaP `11.8187` edge `0.01` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.1873` n `33` status `ready` deltaP `1.9643` edge `0.0416` maxDD `-0.7933`
- `market_context_high->fx_4h` score `0.1482` n `33` status `ready` deltaP `10.6061` edge `-0.005` maxDD `-0.4031`
- `news_risk_high->crypto_major_4h` score `-0.2269` n `39` status `ready` deltaP `13.145` edge `0.0604` maxDD `-10.1694`
- `market_context_high->metal_1h` score `-0.2635` n `33` status `ready` deltaP `1.3291` edge `0.0104` maxDD `-0.243`
- `market_context_high->equity_4h` score `-0.3778` n `33` status `ready` deltaP `-11.9411` edge `0.1081` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.4627` n `39` status `ready` deltaP `-6.2798` edge `0.0053` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5556` n `33` status `ready` deltaP `-2.7491` edge `0.0025` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
