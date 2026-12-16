# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T17:52:29.647417+00:00`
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

- `news_risk_high->unknown_4h` score `786.1805` n `39` status `ready` deltaP `3.8931` edge `65.4963` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `233.7909` n `33` status `ready` deltaP `8.5551` edge `19.4318` maxDD `-0.1676`
- `market_context_high->unknown_1h` score `196.8573` n `33` status `ready` deltaP `2.9623` edge `16.4042` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `97.2675` n `39` status `ready` deltaP `-2.8312` edge `8.1342` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.5829` n `39` status `ready` deltaP `40.812` edge `0.3417` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0937` n `33` status `ready` deltaP `28.2662` edge `0.0924` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.0834` n `39` status `ready` deltaP `24.2339` edge `0.0462` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5724` n `33` status `ready` deltaP `21.1059` edge `0.1012` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1864` n `39` status `ready` deltaP `19.0784` edge `0.0063` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1438` n `33` status `ready` deltaP `19.6607` edge `0.038` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0171` n `33` status `ready` deltaP `16.0754` edge `0.0526` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.7019` n `39` status `ready` deltaP `13.8798` edge `0.0306` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4999` n `39` status `ready` deltaP `11.8187` edge `0.011` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.219` n `33` status `ready` deltaP `2.114` edge `0.0433` maxDD `-0.798`
- `market_context_high->fx_4h` score `0.1395` n `33` status `ready` deltaP `10.4537` edge `-0.0051` maxDD `-0.4031`
- `market_context_high->metal_1h` score `-0.2557` n `33` status `ready` deltaP `1.3291` edge `0.0114` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.2581` n `39` status `ready` deltaP `13.145` edge `0.0564` maxDD `-10.1694`
- `news_risk_high->commodity_1h` score `-0.444` n `39` status `ready` deltaP `-5.9804` edge `0.0057` maxDD `-0.1536`
- `market_context_high->equity_4h` score `-0.4687` n `33` status `ready` deltaP `-12.3984` edge `0.0996` maxDD `-1.4961`
- `market_context_high->index_1h` score `-0.5377` n `33` status `ready` deltaP `-2.4497` edge `0.0028` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
