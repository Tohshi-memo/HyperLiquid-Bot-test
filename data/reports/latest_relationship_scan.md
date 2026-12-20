# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T20:25:04.061647+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10006`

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

- `market_context_high->commodity_24h` score `3.2385` n `46` status `ready` deltaP `37.9946` edge `0.0597` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.7193` n `46` status `ready` deltaP `22.3334` edge `-0.0144` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.1965` n `100` status `ready` deltaP `9.0243` edge `0.0156` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.203` n `100` status `ready` deltaP `1.8789` edge `0.0074` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6607` n `100` status `ready` deltaP `-1.2706` edge `-0.0039` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8515` n `100` status `ready` deltaP `3.1368` edge `-0.0028` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9636` n `100` status `ready` deltaP `-0.2242` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-1.064` n `46` status `ready` deltaP `-12.3515` edge `0.0356` maxDD `-2.1738`
- `market_context_high->crypto_alt_1h` score `-1.3547` n `100` status `ready` deltaP `-2.0747` edge `-0.0575` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3821` n `100` status `ready` deltaP `-10.2796` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5884` n `100` status `ready` deltaP `-11.2706` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0529` n `100` status `ready` deltaP `-5.8237` edge `-0.0065` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5739` n `100` status `ready` deltaP `-3.1211` edge `-0.0631` maxDD `-7.1131`
- `market_context_high->index_24h` score `-2.628` n `46` status `ready` deltaP `-25.6206` edge `-0.022` maxDD `-0.8632`
- `market_context_high->equity_1h` score `-3.2737` n `100` status `ready` deltaP `-14.6622` edge `-0.0665` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4102` n `100` status `ready` deltaP `-16.7994` edge `-0.1205` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2345` n `100` status `ready` deltaP `-6.1277` edge `-0.1993` maxDD `-18.2189`
- `market_context_high->crypto_major_24h` score `-5.0673` n `46` status `ready` deltaP `2.2491` edge `-0.3733` maxDD `-18.6415`
- `market_context_high->crypto_major_4h` score `-5.9499` n `100` status `ready` deltaP `1.2644` edge `-0.1624` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-9.816` n `46` status `ready` deltaP `-35.926` edge `-0.6992` maxDD `-14.5803`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
