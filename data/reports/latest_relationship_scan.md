# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T22:07:26.852831+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9732`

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

- `market_context_high->commodity_24h` score `2.3467` n `53` status `ready` deltaP `29.9373` edge `0.0391` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.4932` n `53` status `ready` deltaP `14.8594` edge `-0.0157` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.1397` n `100` status `ready` deltaP `9.9362` edge `0.0168` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1992` n `100` status `ready` deltaP `1.9521` edge `0.0074` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.5914` n `100` status `ready` deltaP `-0.4491` edge `-0.0036` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8531` n `100` status `ready` deltaP `3.1368` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9816` n `100` status `ready` deltaP `-0.4491` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3305` n `100` status `ready` deltaP `-2.0` edge `-0.0549` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3813` n `100` status `ready` deltaP `-10.2796` edge `-0.0055` maxDD `-0.5779`
- `market_context_high->metal_24h` score `-1.4704` n `53` status `ready` deltaP `-17.2325` edge `0.0168` maxDD `-2.2343`
- `market_context_high->index_1h` score `-1.5693` n `100` status `ready` deltaP `-11.0479` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-1.9994` n `100` status `ready` deltaP `-5.2158` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5164` n `100` status `ready` deltaP `-2.8982` edge `-0.0598` maxDD `-7.1131`
- `market_context_high->index_24h` score `-2.9474` n `53` status `ready` deltaP `-29.6403` edge `-0.0345` maxDD `-0.9948`
- `market_context_high->equity_1h` score `-3.2322` n `100` status `ready` deltaP `-14.2934` edge `-0.0655` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4346` n `100` status `ready` deltaP `-17.1033` edge `-0.1216` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2244` n `100` status `ready` deltaP `-6.1277` edge `-0.198` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.0201` n `100` status `ready` deltaP `0.6565` edge `-0.1642` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-6.2877` n `53` status `ready` deltaP `-2.6409` edge `-0.4927` maxDD `-18.9983`
- `market_context_high->equity_24h` score `-11.5207` n `53` status `ready` deltaP `-39.6586` edge `-0.8307` maxDD `-17.2203`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
