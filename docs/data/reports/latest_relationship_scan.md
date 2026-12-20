# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T17:22:30.150926+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10086`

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

- `market_context_high->commodity_24h` score `3.4062` n `34` status `ready` deltaP `34.4362` edge `0.0974` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.518` n `34` status `ready` deltaP `19.0462` edge `-0.0183` maxDD `-1.048`
- `market_context_high->commodity_1h` score `-0.2334` n `100` status `ready` deltaP `1.3533` edge `0.007` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.2403` n `100` status `ready` deltaP `8.2561` edge `0.0151` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.6788` n `100` status `ready` deltaP `-1.497` edge `-0.0039` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8459` n `100` status `ready` deltaP `3.2744` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9564` n `100` status `ready` deltaP `-0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-0.9737` n `34` status `ready` deltaP `-16.0846` edge `0.0677` maxDD `-2.1572`
- `market_context_high->crypto_alt_1h` score `-1.3477` n `100` status `ready` deltaP `-2.0` edge `-0.0571` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3737` n `100` status `ready` deltaP `-10.1341` edge `-0.0055` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.6184` n `100` status `ready` deltaP `-11.6467` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->index_24h` score `-1.652` n `34` status `ready` deltaP `-17.8411` edge `0.0043` maxDD `-0.7719`
- `market_context_high->metal_4h` score `-1.9753` n `100` status `ready` deltaP `-4.9146` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5308` n `100` status `ready` deltaP `-2.8982` edge `-0.061` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2478` n `100` status `ready` deltaP `-14.4431` edge `-0.0658` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.358` n `100` status `ready` deltaP `-16.2012` edge `-0.1178` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.1812` n `100` status `ready` deltaP `-5.372` edge `-0.1975` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.7779` n `100` status `ready` deltaP `2.0183` edge `-0.1531` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-6.2058` n `34` status `ready` deltaP `-13.4804` edge `-0.4144` maxDD `-18.6415`
- `market_context_high->equity_24h` score `-6.4241` n `34` status `ready` deltaP `-26.1744` edge `-0.4178` maxDD `-11.5041`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
