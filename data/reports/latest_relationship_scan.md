# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T19:07:36.005692+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9176`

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

- `news_risk_high->unknown_4h` score `786.769` n `39` status `ready` deltaP `4.3504` edge `65.5423` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `233.9882` n `33` status `ready` deltaP `9.0124` edge `19.4452` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.9712` n `33` status `ready` deltaP `2.9623` edge `16.4137` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `105.1414` n `39` status `ready` deltaP `-2.8312` edge `8.7904` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.5306` n `39` status `ready` deltaP `40.812` edge `0.335` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.933` n `33` status `ready` deltaP `27.8171` edge `0.082` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.1862` n `39` status `ready` deltaP `24.8437` edge `0.0507` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5283` n `33` status `ready` deltaP `20.4962` edge `0.0996` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1998` n `39` status `ready` deltaP `19.2308` edge `0.0064` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1157` n `33` status `ready` deltaP `19.2116` edge `0.0374` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0839` n `33` status `ready` deltaP `16.6852` edge `0.0571` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.6577` n `39` status `ready` deltaP `13.2701` edge `0.029` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.468` n `39` status `ready` deltaP `11.5193` edge `0.0089` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1482` n `33` status `ready` deltaP `10.6061` edge `-0.005` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.1022` n `33` status `ready` deltaP `1.6649` edge `0.0365` maxDD `-0.7933`
- `news_risk_high->crypto_major_4h` score `-0.2496` n `39` status `ready` deltaP `12.9925` edge `0.0585` maxDD `-10.1694`
- `market_context_high->metal_1h` score `-0.2876` n `33` status `ready` deltaP `1.0297` edge `0.0093` maxDD `-0.243`
- `market_context_high->equity_4h` score `-0.3567` n `33` status `ready` deltaP `-11.9411` edge `0.1108` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.472` n `39` status `ready` deltaP `-6.4295` edge `0.0051` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5759` n `33` status `ready` deltaP `-3.0485` edge `0.0019` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
