# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T23:22:35.462575+00:00`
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

- `market_context_high->commodity_24h` score `1.607` n `58` status `ready` deltaP `23.1058` edge `0.023` maxDD `-1.45`
- `market_context_high->commodity_4h` score `-0.094` n `100` status `ready` deltaP `10.6195` edge `0.0181` maxDD `-0.4094`
- `market_context_high->fx_24h` score `-0.1807` n `58` status `ready` deltaP `9.4918` edge `-0.0194` maxDD `-1.048`
- `market_context_high->commodity_1h` score `-0.2951` n `103` status `ready` deltaP `0.4084` edge `0.0054` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.584` n `103` status `ready` deltaP `0.186` edge `-0.0008` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6655` n `103` status `ready` deltaP `-1.3066` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8606` n `100` status `ready` deltaP `3.0533` edge `-0.0034` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3775` n `100` status `ready` deltaP `-10.207` edge `-0.0055` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.4923` n `103` status `ready` deltaP `-10.1215` edge `-0.006` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6903` n `103` status `ready` deltaP `-3.0987` edge `-0.0662` maxDD `-6.388`
- `market_context_high->metal_4h` score `-2.0528` n `100` status `ready` deltaP `-5.5982` edge `-0.008` maxDD `-1.7265`
- `market_context_high->metal_24h` score `-2.3349` n `58` status `ready` deltaP `-16.8954` edge `0.0092` maxDD `-2.2908`
- `market_context_high->crypto_major_1h` score `-2.7279` n `103` status `ready` deltaP `-3.9969` edge `-0.0701` maxDD `-7.1131`
- `market_context_high->index_24h` score `-3.0578` n `58` status `ready` deltaP `-30.3663` edge `-0.0423` maxDD `-1.1157`
- `market_context_high->equity_1h` score `-3.1979` n `103` status `ready` deltaP `-13.6373` edge `-0.0638` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.4702` n `100` status `ready` deltaP `-17.3379` edge `-0.1246` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.1268` n `100` status `ready` deltaP `-5.7504` edge `-0.188` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.9494` n `100` status `ready` deltaP `0.8798` edge `-0.1598` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-8.4389` n `58` status `ready` deltaP `-6.5446` edge `-0.6413` maxDD `-27.0922`
- `market_context_high->equity_24h` score `-12.7119` n `58` status `ready` deltaP `-41.7731` edge `-0.9181` maxDD `-19.6514`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
