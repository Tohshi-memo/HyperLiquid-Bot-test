# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T22:52:27.386311+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8928`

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

- `news_risk_high->unknown_4h` score `790.0592` n `39` status `ready` deltaP `4.1979` edge `65.8175` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `237.2784` n `33` status `ready` deltaP `8.8599` edge `19.7204` maxDD `-0.1677`
- `news_risk_high->unknown_24h` score `209.9926` n `39` status `ready` deltaP `-2.8312` edge `17.528` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `196.0544` n `33` status `ready` deltaP `3.112` edge `16.3363` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.3824` n `39` status `ready` deltaP `40.812` edge `0.316` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0061` n `33` status `ready` deltaP `28.1165` edge `0.0861` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.9914` n `39` status `ready` deltaP `23.6242` edge `0.0426` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.4022` n `33` status `ready` deltaP `18.9718` edge `0.0936` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.201` n `39` status `ready` deltaP `19.2308` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0713` n `33` status `ready` deltaP `18.4631` edge `0.0367` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.9573` n `33` status `ready` deltaP `15.4657` edge `0.049` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.5317` n `39` status `ready` deltaP `11.7457` edge `0.023` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4571` n `39` status `ready` deltaP `10.9205` edge `0.0115` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.149` n `33` status `ready` deltaP `10.6061` edge `-0.0049` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.1358` n `33` status `ready` deltaP `1.3655` edge `0.0413` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.2985` n `33` status `ready` deltaP `0.4309` edge `0.0119` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5164` n `39` status `ready` deltaP `-7.178` edge `0.0044` maxDD `-0.1536`
- `news_risk_high->crypto_major_4h` score `-0.554` n `39` status `ready` deltaP `11.773` edge `0.0276` maxDD `-10.1694`
- `market_context_high->index_1h` score `-0.5883` n `33` status `ready` deltaP `-3.3479` edge `0.0023` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6381` n `39` status `ready` deltaP `-6.5792` edge `0.0007` maxDD `-0.0917`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
