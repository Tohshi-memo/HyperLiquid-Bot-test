# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T19:22:39.267597+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10068`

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

- `market_context_high->commodity_24h` score `3.3028` n `42` status `ready` deltaP `37.0141` edge `0.0716` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.5887` n `42` status `ready` deltaP `20.0462` edge `-0.0159` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.218` n `100` status `ready` deltaP `8.6408` edge `0.0154` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2286` n `100` status `ready` deltaP `1.4305` edge `0.0071` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6595` n `100` status `ready` deltaP `-1.2706` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8487` n `100` status `ready` deltaP `3.2055` edge `-0.0029` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9385` n `100` status `ready` deltaP `0.0747` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-1.276` n `42` status `ready` deltaP `-17.7478` edge `0.0444` maxDD `-2.1738`
- `market_context_high->crypto_alt_1h` score `-1.3539` n `100` status `ready` deltaP `-2.0747` edge `-0.0574` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3704` n `100` status `ready` deltaP `-10.0548` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5764` n `100` status `ready` deltaP `-11.1211` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0203` n `100` status `ready` deltaP `-5.446` edge `-0.0063` maxDD `-1.7265`
- `market_context_high->index_24h` score `-2.4456` n `42` status `ready` deltaP `-25.0268` edge `-0.0153` maxDD `-0.845`
- `market_context_high->crypto_major_1h` score `-2.5571` n `100` status `ready` deltaP `-2.9716` edge `-0.0627` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2545` n `100` status `ready` deltaP `-14.5127` edge `-0.0659` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3664` n `100` status `ready` deltaP `-16.2725` edge `-0.1184` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.1727` n `100` status `ready` deltaP `-5.5982` edge `-0.1949` maxDD `-18.2189`
- `market_context_high->crypto_major_24h` score `-5.337` n `42` status `ready` deltaP `-1.9023` edge `-0.3802` maxDD `-18.6415`
- `market_context_high->crypto_major_4h` score `-5.8284` n `100` status `ready` deltaP `1.793` edge `-0.1558` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-8.9576` n `42` status `ready` deltaP `-33.3457` edge `-0.6318` maxDD `-13.8782`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
