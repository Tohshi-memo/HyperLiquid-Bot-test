# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T10:07:28.110319+00:00`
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

- `news_risk_high->unknown_4h` score `853.0324` n `39` status `ready` deltaP `4.8077` edge `71.0612` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `630.5702` n `39` status `ready` deltaP `-3.352` edge `52.5796` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `300.2516` n `33` status `ready` deltaP `9.4697` edge `24.9641` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `208.324` n `33` status `ready` deltaP `5.5072` edge `17.3428` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.3204` n `39` status `ready` deltaP `33.6939` edge `0.2273` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.608` n `33` status `ready` deltaP `26.3201` edge `0.0649` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4703` n `39` status `ready` deltaP `19.6608` edge `0.0256` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.28` n `39` status `ready` deltaP `19.993` edge `0.008` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.2208` n `33` status `ready` deltaP `16.5327` edge `0.0866` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0425` n `33` status `ready` deltaP `18.3134` edge `0.034` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6186` n `33` status `ready` deltaP `11.5023` edge `0.032` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3502` n `39` status `ready` deltaP `9.3066` edge `0.016` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.2974` n `39` status `ready` deltaP `8.8247` edge `0.005` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.2003` n `33` status `ready` deltaP `11.3683` edge `-0.0034` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.3115` n `33` status `ready` deltaP `-0.4309` edge `0.016` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4581` n `33` status `ready` deltaP `-1.6649` edge `0.0054` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5453` n `39` status `ready` deltaP `-7.3277` edge `0.0017` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6194` n `39` status `ready` deltaP `-6.2798` edge `0.0011` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.6506` n `33` status `ready` deltaP `-4.2461` edge `0.0003` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8926` n `39` status `ready` deltaP `-3.5468` edge `-0.0028` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
