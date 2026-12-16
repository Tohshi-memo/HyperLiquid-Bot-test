# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T23:07:26.490833+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8894`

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

- `news_risk_high->unknown_4h` score `790.2068` n `39` status `ready` deltaP `4.1979` edge `65.8298` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `237.426` n `33` status `ready` deltaP `8.8599` edge `19.7327` maxDD `-0.1677`
- `news_risk_high->unknown_24h` score `221.6794` n `39` status `ready` deltaP `-2.8312` edge `18.5019` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `196.1264` n `33` status `ready` deltaP `3.112` edge `16.3423` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.3707` n `39` status `ready` deltaP `40.812` edge `0.3145` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0073` n `33` status `ready` deltaP `28.1165` edge `0.0862` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.9648` n `39` status `ready` deltaP `23.4717` edge `0.0414` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.3911` n `33` status `ready` deltaP `18.8193` edge `0.0932` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1888` n `39` status `ready` deltaP `19.0784` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0791` n `33` status `ready` deltaP `18.6128` edge `0.0367` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.94` n `33` status `ready` deltaP `15.3132` edge `0.0478` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.5206` n `39` status `ready` deltaP `11.5932` edge `0.0226` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4478` n `39` status `ready` deltaP `10.7708` edge `0.0113` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1411` n `33` status `ready` deltaP `10.4537` edge `-0.0049` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.1143` n `33` status `ready` deltaP `1.2158` edge `0.0405` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3078` n `33` status `ready` deltaP `0.2812` edge `0.0117` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5086` n `39` status `ready` deltaP `-7.0283` edge `0.0044` maxDD `-0.1536`
- `news_risk_high->crypto_major_4h` score `-0.5908` n `39` status `ready` deltaP `11.6206` edge `0.0239` maxDD `-10.1694`
- `market_context_high->index_1h` score `-0.5969` n `33` status `ready` deltaP `-3.4976` edge `0.0022` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6295` n `39` status `ready` deltaP `-6.4295` edge `0.0008` maxDD `-0.0917`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
