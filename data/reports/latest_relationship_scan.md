# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T09:37:39.817381+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8589`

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

- `news_risk_high->unknown_4h` score `855.5586` n `39` status `ready` deltaP `4.9601` edge `71.2707` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `630.7119` n `39` status `ready` deltaP `-3.0048` edge `52.5891` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `302.7778` n `33` status `ready` deltaP `9.6221` edge `25.1736` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `208.2737` n `33` status `ready` deltaP `5.2078` edge `17.3406` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.3751` n `39` status `ready` deltaP `34.0412` edge `0.232` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.6404` n `33` status `ready` deltaP `26.6195` edge `0.0656` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4643` n `39` status `ready` deltaP `19.6608` edge `0.0251` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.3056` n `39` status `ready` deltaP `20.2979` edge `0.0081` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1948` n `33` status `ready` deltaP `16.2279` edge `0.0853` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0409` n `33` status `ready` deltaP `18.3134` edge `0.0338` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6147` n `33` status `ready` deltaP `11.5023` edge `0.0315` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3242` n `39` status `ready` deltaP `9.0018` edge `0.0147` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.2873` n `39` status `ready` deltaP `8.675` edge `0.0047` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.217` n `33` status `ready` deltaP `11.6732` edge `-0.0033` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.3055` n `33` status `ready` deltaP `-0.4309` edge `0.0165` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4683` n `33` status `ready` deltaP `-1.8146` edge `0.0051` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5468` n `39` status `ready` deltaP `-7.3277` edge `0.0015` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.628` n `39` status `ready` deltaP `-6.4295` edge `0.001` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.6499` n `33` status `ready` deltaP `-4.2461` edge `0.0004` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8914` n `39` status `ready` deltaP `-3.5468` edge `-0.0027` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
