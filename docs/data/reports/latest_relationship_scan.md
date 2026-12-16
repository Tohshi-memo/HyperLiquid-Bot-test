# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T18:52:48.575187+00:00`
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

- `news_risk_high->unknown_4h` score `786.8506` n `39` status `ready` deltaP `4.3504` edge `65.5491` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `234.0698` n `33` status `ready` deltaP `9.0124` edge `19.452` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.9892` n `33` status `ready` deltaP `2.9623` edge `16.4152` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `103.5958` n `39` status `ready` deltaP `-2.8312` edge `8.6616` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.54` n `39` status `ready` deltaP `40.812` edge `0.3362` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9846` n `33` status `ready` deltaP `27.9668` edge `0.0853` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.179` n `39` status `ready` deltaP `24.8437` edge `0.0501` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5393` n `33` status `ready` deltaP `20.6486` edge `0.1` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1998` n `39` status `ready` deltaP `19.2308` edge `0.0064` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1243` n `33` status `ready` deltaP `19.3613` edge `0.0375` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0792` n `33` status `ready` deltaP `16.6852` edge `0.0565` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.6688` n `39` status `ready` deltaP `13.4225` edge `0.0294` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4796` n `39` status `ready` deltaP `11.669` edge `0.0094` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1482` n `33` status `ready` deltaP `10.6061` edge `-0.005` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.1466` n `33` status `ready` deltaP `1.8146` edge `0.0392` maxDD `-0.7933`
- `news_risk_high->crypto_major_4h` score `-0.2387` n `39` status `ready` deltaP `12.9925` edge `0.0599` maxDD `-10.1694`
- `market_context_high->metal_1h` score `-0.2759` n `33` status `ready` deltaP `1.1794` edge `0.0098` maxDD `-0.243`
- `market_context_high->equity_4h` score `-0.3715` n `33` status `ready` deltaP `-11.9411` edge `0.1089` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.4635` n `39` status `ready` deltaP `-6.2798` edge `0.0052` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5658` n `33` status `ready` deltaP `-2.8988` edge `0.0022` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
