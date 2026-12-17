# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T10:22:25.583665+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8808`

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

- `news_risk_high->unknown_4h` score `853.0372` n `39` status `ready` deltaP `4.8077` edge `71.0616` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `630.5174` n `39` status `ready` deltaP `-3.352` edge `52.5752` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `300.2564` n `33` status `ready` deltaP `9.4697` edge `24.9645` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `208.3204` n `33` status `ready` deltaP `5.5072` edge `17.3425` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.2926` n `39` status `ready` deltaP `33.5203` edge `0.2249` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.5937` n `33` status `ready` deltaP `26.1704` edge `0.0647` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4715` n `39` status `ready` deltaP `19.6608` edge `0.0257` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.2666` n `39` status `ready` deltaP `19.8406` edge `0.0079` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.2341` n `33` status `ready` deltaP `16.6852` edge `0.0873` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0409` n `33` status `ready` deltaP `18.3134` edge `0.0338` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6194` n `33` status `ready` deltaP `11.5023` edge `0.0321` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3636` n `39` status `ready` deltaP `9.4591` edge `0.0167` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.299` n `39` status `ready` deltaP `8.8247` edge `0.0052` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1916` n `33` status `ready` deltaP `11.2159` edge `-0.0035` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.3079` n `33` status `ready` deltaP `-0.4309` edge `0.0163` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4566` n `33` status `ready` deltaP `-1.6649` edge `0.0056` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5468` n `39` status `ready` deltaP `-7.3277` edge `0.0015` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6116` n `39` status `ready` deltaP `-6.1301` edge `0.0011` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.6506` n `33` status `ready` deltaP `-4.2461` edge `0.0003` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8926` n `39` status `ready` deltaP `-3.5468` edge `-0.0028` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
