# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T22:22:32.587682+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9636`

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

- `market_context_high->commodity_24h` score `2.1981` n `54` status `ready` deltaP `28.4698` edge `0.0365` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.3925` n `54` status `ready` deltaP `13.7063` edge `-0.0164` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.1302` n `100` status `ready` deltaP `10.0881` edge `0.017` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2085` n `100` status `ready` deltaP `1.8024` edge `0.0072` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.5794` n `100` status `ready` deltaP `-0.2994` edge `-0.0036` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8531` n `100` status `ready` deltaP `3.1368` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9696` n `100` status `ready` deltaP `-0.2994` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3289` n `100` status `ready` deltaP `-2.0` edge `-0.0547` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3726` n `100` status `ready` deltaP `-10.1277` edge `-0.0054` maxDD `-0.5779`
- `market_context_high->metal_24h` score `-1.5243` n `54` status `ready` deltaP `-17.8265` edge `0.0141` maxDD `-2.2545`
- `market_context_high->index_1h` score `-1.5693` n `100` status `ready` deltaP `-11.0479` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.003` n `100` status `ready` deltaP `-5.2158` edge `-0.0064` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5128` n `100` status `ready` deltaP `-2.8982` edge `-0.0595` maxDD `-7.1131`
- `market_context_high->index_24h` score `-2.9897` n `54` status `ready` deltaP `-30.1295` edge `-0.0363` maxDD `-1.0238`
- `market_context_high->equity_1h` score `-3.231` n `100` status `ready` deltaP `-14.2934` edge `-0.0654` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4377` n `100` status `ready` deltaP `-17.1033` edge `-0.122` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2087` n `100` status `ready` deltaP `-5.9757` edge `-0.197` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.0225` n `100` status `ready` deltaP `0.6565` edge `-0.1644` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-6.6133` n `54` status `ready` deltaP `-3.4795` edge `-0.5153` maxDD `-20.0827`
- `market_context_high->equity_24h` score `-11.7639` n `54` status `ready` deltaP `-40.1128` edge `-0.8488` maxDD `-17.691`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
