# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T18:22:31.426492+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9161`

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

- `news_risk_high->unknown_4h` score `786.8732` n `39` status `ready` deltaP `4.1979` edge `65.552` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `234.0924` n `33` status `ready` deltaP `8.8599` edge `19.4549` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.9928` n `33` status `ready` deltaP `2.9623` edge `16.4155` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `100.501` n `39` status `ready` deltaP `-2.8312` edge `8.4037` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.5634` n `39` status `ready` deltaP `40.812` edge `0.3392` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0781` n `33` status `ready` deltaP `28.2662` edge `0.0911` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.1342` n `39` status `ready` deltaP `24.5388` edge `0.0484` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5606` n `33` status `ready` deltaP `20.9535` edge `0.1007` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1986` n `39` status `ready` deltaP `19.2308` edge `0.0063` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1344` n `33` status `ready` deltaP `19.511` edge `0.0378` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0501` n `33` status `ready` deltaP `16.3803` edge `0.0548` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.6901` n `39` status `ready` deltaP `13.7274` edge `0.0301` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.496` n `39` status `ready` deltaP `11.8187` edge `0.0105` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.2161` n `33` status `ready` deltaP `2.114` edge `0.043` maxDD `-0.7933`
- `market_context_high->fx_4h` score `0.1474` n `33` status `ready` deltaP `10.6061` edge `-0.0051` maxDD `-0.4031`
- `news_risk_high->crypto_major_4h` score `-0.2323` n `39` status `ready` deltaP `13.145` edge `0.0597` maxDD `-10.1694`
- `market_context_high->metal_1h` score `-0.2596` n `33` status `ready` deltaP `1.3291` edge `0.0109` maxDD `-0.243`
- `market_context_high->equity_4h` score `-0.4083` n `33` status `ready` deltaP `-12.0935` edge `0.1052` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.4533` n `39` status `ready` deltaP `-6.1301` edge `0.0055` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5463` n `33` status `ready` deltaP `-2.5994` edge `0.0027` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
