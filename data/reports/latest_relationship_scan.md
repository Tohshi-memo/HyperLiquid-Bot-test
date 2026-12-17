# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T09:22:33.419283+00:00`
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

- `news_risk_high->unknown_4h` score `855.5598` n `39` status `ready` deltaP `4.9601` edge `71.2708` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `630.7786` n `39` status `ready` deltaP `-2.8312` edge `52.5935` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `302.779` n `33` status `ready` deltaP `9.6221` edge `25.1737` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `208.2641` n `33` status `ready` deltaP `5.2078` edge `17.3398` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.4029` n `39` status `ready` deltaP `34.2148` edge `0.2344` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.6608` n `33` status `ready` deltaP `26.7692` edge `0.0663` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4607` n `39` status `ready` deltaP `19.6608` edge `0.0248` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.319` n `39` status `ready` deltaP `20.4503` edge `0.0082` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1798` n `33` status `ready` deltaP `16.0754` edge `0.0844` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0316` n `33` status `ready` deltaP `18.1637` edge `0.0336` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6124` n `33` status `ready` deltaP `11.5023` edge `0.0312` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3093` n `39` status `ready` deltaP `8.8493` edge `0.0138` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.2873` n `39` status `ready` deltaP `8.675` edge `0.0047` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.2257` n `33` status `ready` deltaP `11.8256` edge `-0.0032` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.2959` n `33` status `ready` deltaP `-0.4309` edge `0.0173` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4683` n `33` status `ready` deltaP `-1.8146` edge `0.0051` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5562` n `39` status `ready` deltaP `-7.4774` edge `0.0013` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6358` n `39` status `ready` deltaP `-6.5792` edge `0.001` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.6491` n `33` status `ready` deltaP `-4.2461` edge `0.0005` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8902` n `39` status `ready` deltaP `-3.5468` edge `-0.0026` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
