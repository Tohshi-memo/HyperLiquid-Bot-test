# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T00:07:47.651687+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8940`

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

- `news_risk_high->unknown_4h` score `790.5944` n `39` status `ready` deltaP `4.1979` edge `65.8621` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `269.9866` n `39` status `ready` deltaP `-2.8312` edge `22.5275` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `237.8136` n `33` status `ready` deltaP `8.8599` edge `19.765` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.2536` n `33` status `ready` deltaP `3.2617` edge `16.3519` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.2854` n `39` status `ready` deltaP `40.1175` edge `0.3082` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9798` n `33` status `ready` deltaP `27.9668` edge `0.0849` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.868` n `39` status `ready` deltaP `22.862` edge `0.0374` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.3446` n `33` status `ready` deltaP `18.2096` edge `0.0913` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.151` n `39` status `ready` deltaP `18.621` edge `0.0064` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0869` n `33` status `ready` deltaP `18.7625` edge `0.0367` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.8771` n `33` status `ready` deltaP `14.7035` edge `0.0438` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4741` n `39` status `ready` deltaP `10.9835` edge `0.0207` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4166` n `39` status `ready` deltaP `10.3217` edge `0.0103` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1165` n `33` status `ready` deltaP `9.9963` edge `-0.005` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.0891` n `33` status `ready` deltaP `1.0661` edge `0.0394` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.339` n `33` status `ready` deltaP `-0.1679` edge `0.0107` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5008` n `39` status `ready` deltaP `-6.8786` edge `0.0044` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5969` n `33` status `ready` deltaP `-3.4976` edge `0.0022` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6295` n `39` status `ready` deltaP `-6.4295` edge `0.0008` maxDD `-0.0917`
- `news_risk_high->crypto_major_4h` score `-0.7216` n `39` status `ready` deltaP `11.0108` edge `0.0112` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
