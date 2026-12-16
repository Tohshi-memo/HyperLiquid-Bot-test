# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T17:07:43.422737+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9143`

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

- `news_risk_high->unknown_4h` score `785.9243` n `39` status `ready` deltaP `3.4357` edge `65.478` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `233.5347` n `33` status `ready` deltaP `8.0977` edge `19.4135` maxDD `-0.1676`
- `market_context_high->unknown_1h` score `196.8045` n `33` status `ready` deltaP `2.9623` edge `16.3998` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `92.5863` n `39` status `ready` deltaP `-2.8312` edge `7.7441` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.6078` n `39` status `ready` deltaP `40.812` edge `0.3449` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0901` n `33` status `ready` deltaP `28.2662` edge `0.0921` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.0144` n `39` status `ready` deltaP `23.7766` edge `0.0435` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5622` n `33` status `ready` deltaP `20.9535` edge `0.1009` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1596` n `39` status `ready` deltaP `18.7735` edge `0.0061` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.136` n `33` status `ready` deltaP `19.511` edge `0.038` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.9722` n `33` status `ready` deltaP `15.6181` edge `0.0499` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.6916` n `39` status `ready` deltaP `13.7274` edge `0.0303` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.5186` n `39` status `ready` deltaP `12.1181` edge `0.0114` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.2586` n `33` status `ready` deltaP `2.4134` edge `0.0446` maxDD `-0.798`
- `market_context_high->fx_4h` score `0.1221` n `33` status `ready` deltaP `10.1488` edge `-0.0053` maxDD `-0.4031`
- `market_context_high->metal_1h` score `-0.237` n `33` status `ready` deltaP `1.6285` edge `0.0118` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.3229` n `39` status `ready` deltaP `12.9925` edge `0.0491` maxDD `-10.1694`
- `news_risk_high->commodity_1h` score `-0.4518` n `39` status `ready` deltaP `-6.1301` edge `0.0057` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5198` n `33` status `ready` deltaP `-2.1503` edge `0.0031` maxDD `-0.0993`
- `market_context_high->equity_4h` score `-0.5494` n `33` status `ready` deltaP `-12.8557` edge `0.0923` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
