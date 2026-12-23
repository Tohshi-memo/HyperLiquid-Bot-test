# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T00:37:58.598007+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8688`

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

- `market_context_high->fx_1h` score `-0.4105` n `115` status `ready` deltaP `1.7821` edge `-0.0025` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4905` n `109` status `ready` deltaP `5.4441` edge `0.0223` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.5909` n `115` status `ready` deltaP `-2.8013` edge `-0.0068` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-0.9515` n `115` status `ready` deltaP `6.6741` edge `0.0035` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-0.9855` n `115` status `ready` deltaP `4.9245` edge `-0.014` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.2968` n `115` status `ready` deltaP `-3.1007` edge `-0.0081` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.5118` n `115` status `ready` deltaP `-9.7579` edge `-0.0094` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.7771` n `115` status `ready` deltaP `-1.7616` edge `-0.0106` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.2301` n `115` status `ready` deltaP `-10.6655` edge `-0.011` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.5275` n `115` status `ready` deltaP `-7.2702` edge `-0.1089` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.0825` n `109` status `ready` deltaP `-4.1571` edge `-0.1293` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.473` n `115` status `ready` deltaP `-15.1207` edge `-0.1476` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.7203` n `109` status `ready` deltaP `0.0159` edge `-0.0076` maxDD `-5.5361`
- `market_context_high->index_24h` score `-4.1247` n `109` status `ready` deltaP `-18.5876` edge `-0.0677` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-4.2153` n `115` status `ready` deltaP `-16.5582` edge `-0.0959` maxDD `-6.2655`
- `market_context_high->crypto_major_4h` score `-4.6583` n `115` status `ready` deltaP `0.5143` edge `-0.2588` maxDD `-20.6814`
- `market_context_high->crypto_major_1h` score `-4.8303` n `115` status `ready` deltaP `-10.3567` edge `-0.1291` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-6.7441` n `115` status `ready` deltaP `-2.4788` edge `-0.2368` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-17.7332` n `109` status `ready` deltaP `-22.6045` edge `-0.7923` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.0875` n `109` status `ready` deltaP `-25.3775` edge `-1.5105` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
