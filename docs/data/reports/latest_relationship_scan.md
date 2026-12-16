# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T21:07:29.261433+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8988`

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

- `news_risk_high->unknown_4h` score `789.9872` n `39` status `ready` deltaP `4.1979` edge `65.8115` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `237.2064` n `33` status `ready` deltaP `8.8599` edge `19.7144` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `198.458` n `33` status `ready` deltaP `3.112` edge `16.5366` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `131.6962` n `39` status `ready` deltaP `-2.8312` edge `11.0033` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.4604` n `39` status `ready` deltaP `40.812` edge `0.326` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.969` n `33` status `ready` deltaP `27.8171` edge `0.085` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.2052` n `39` status `ready` deltaP `24.6912` edge `0.0533` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.4881` n `33` status `ready` deltaP `20.0388` edge `0.0975` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2668` n `39` status `ready` deltaP `19.993` edge `0.0069` maxDD `-0.1029`
- `market_context_high->metal_4h` score `1.0962` n `33` status `ready` deltaP `16.5327` edge `0.0597` maxDD `-0.6833`
- `market_context_high->commodity_1h` score `1.0838` n `33` status `ready` deltaP `18.6128` edge `0.0373` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.6176` n `39` status `ready` deltaP `12.8127` edge `0.0269` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4844` n `39` status `ready` deltaP `11.3696` edge `0.012` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1917` n `33` status `ready` deltaP `11.3683` edge `-0.0045` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.089` n `33` status `ready` deltaP `1.3655` edge `0.0374` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.2712` n `33` status `ready` deltaP `0.88` edge `0.0124` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.2747` n `39` status `ready` deltaP `12.8401` edge `0.0563` maxDD `-10.1694`
- `market_context_high->equity_4h` score `-0.3419` n `33` status `ready` deltaP `-11.9411` edge `0.1127` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.5039` n `39` status `ready` deltaP `-7.0283` edge `0.005` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5899` n `33` status `ready` deltaP `-3.3479` edge `0.0021` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
