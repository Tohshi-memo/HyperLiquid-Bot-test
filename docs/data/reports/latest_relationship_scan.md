# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T08:52:33.398748+00:00`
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

- `news_risk_high->unknown_4h` score `850.5354` n `39` status `ready` deltaP `4.9601` edge `70.8521` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `630.5254` n `39` status `ready` deltaP `-2.8312` edge `52.5724` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `297.7546` n `33` status `ready` deltaP `9.6221` edge `24.755` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `203.1413` n `33` status `ready` deltaP `4.9084` edge `16.9149` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.4584` n `39` status `ready` deltaP `34.562` edge `0.2392` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7063` n `33` status `ready` deltaP `27.0686` edge `0.0681` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4547` n `39` status `ready` deltaP `19.6608` edge `0.0243` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.3312` n `39` status `ready` deltaP `20.6028` edge `0.0082` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1515` n `33` status `ready` deltaP `15.7705` edge `0.0828` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0293` n `33` status `ready` deltaP `18.1637` edge `0.0333` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6085` n `33` status `ready` deltaP `11.5023` edge `0.0307` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.2881` n `39` status `ready` deltaP `8.675` edge `0.0048` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2809` n `39` status `ready` deltaP `8.5444` edge `0.0122` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.2336` n `33` status `ready` deltaP `11.9781` edge `-0.0032` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.2851` n `33` status `ready` deltaP `-0.4309` edge `0.0182` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4675` n `33` status `ready` deltaP `-1.8146` edge `0.0052` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5585` n `39` status `ready` deltaP `-7.4774` edge `0.001` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6358` n `39` status `ready` deltaP `-6.5792` edge `0.001` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.6491` n `33` status `ready` deltaP `-4.2461` edge `0.0005` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8902` n `39` status `ready` deltaP `-3.5468` edge `-0.0026` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
