# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T04:37:38.296409+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9088`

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

- `news_risk_high->unknown_4h` score `802.0697` n `39` status `ready` deltaP `3.8931` edge `66.8204` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `485.965` n `39` status `ready` deltaP `-2.8312` edge `40.5257` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `249.2889` n `33` status `ready` deltaP `8.5551` edge `20.7233` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.7023` n `33` status `ready` deltaP `3.8605` edge `16.3853` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.9113` n `39` status `ready` deltaP `37.5134` edge `0.2776` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7903` n `33` status `ready` deltaP `27.2183` edge `0.0741` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.6693` n `39` status `ready` deltaP `21.3376` edge `0.031` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.2594` n `39` status `ready` deltaP `19.8406` edge `0.0073` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1672` n `33` status `ready` deltaP `15.923` edge `0.0838` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0246` n `33` status `ready` deltaP `18.014` edge `0.0337` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.7479` n `33` status `ready` deltaP `13.1791` edge `0.0374` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.3776` n `39` status `ready` deltaP `10.0223` edge `0.0073` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2967` n `39` status `ready` deltaP `8.6969` edge `0.0132` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1869` n `33` status `ready` deltaP `11.2159` edge `-0.0041` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.0957` n `33` status `ready` deltaP `0.7667` edge `0.026` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3779` n `33` status `ready` deltaP `-0.4673` edge `0.0077` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5632` n `39` status `ready` deltaP `-7.6271` edge `0.0014` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5946` n `33` status `ready` deltaP `-3.3479` edge `0.0015` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.628` n `39` status `ready` deltaP `-6.4295` edge `0.001` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.8064` n `39` status `ready` deltaP `-2.6486` edge `-0.0016` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
