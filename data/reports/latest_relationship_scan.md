# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T23:07:29.629440+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9444`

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

- `market_context_high->commodity_24h` score `1.7518` n `57` status `ready` deltaP `24.3762` edge `0.0266` maxDD `-1.45`
- `market_context_high->fx_24h` score `-0.0424` n `57` status `ready` deltaP `10.4899` edge `-0.0187` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.1058` n `100` status `ready` deltaP `10.4673` edge `0.0176` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2719` n `102` status `ready` deltaP `0.7632` edge `0.006` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6201` n `102` status `ready` deltaP `-0.2994` edge `-0.0022` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6265` n `102` status `ready` deltaP `-0.8307` edge `-0.0037` maxDD `-0.4377`
- `market_context_high->fx_4h` score `-0.8598` n `100` status `ready` deltaP `3.0533` edge `-0.0033` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3775` n `100` status `ready` deltaP `-10.207` edge `-0.0055` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5435` n `102` status `ready` deltaP `-10.7021` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->metal_24h` score `-1.5708` n `57` status `ready` deltaP `-17.9021` edge `0.0091` maxDD `-2.2908`
- `market_context_high->crypto_alt_1h` score `-1.5965` n `102` status `ready` deltaP `-2.7915` edge `-0.0642` maxDD `-6.083`
- `market_context_high->metal_4h` score `-2.0359` n `100` status `ready` deltaP `-5.446` edge `-0.0076` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.6674` n `102` status `ready` deltaP `-3.54` edge `-0.0681` maxDD `-7.1131`
- `market_context_high->index_24h` score `-3.0256` n `57` status `ready` deltaP `-29.9126` edge `-0.0412` maxDD `-1.1157`
- `market_context_high->equity_1h` score `-3.2655` n `102` status `ready` deltaP `-14.2274` edge `-0.0655` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.4694` n `100` status `ready` deltaP `-17.3379` edge `-0.1245` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.162` n `100` status `ready` deltaP `-5.9026` edge `-0.1915` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.9892` n `100` status `ready` deltaP `0.7275` edge `-0.1621` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-8.069` n `57` status `ready` deltaP `-5.8186` edge `-0.6158` maxDD `-25.725`
- `market_context_high->equity_24h` score `-12.5174` n `57` status `ready` deltaP `-41.3799` edge `-0.904` maxDD `-19.3278`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
