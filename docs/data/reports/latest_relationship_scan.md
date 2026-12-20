# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T21:52:33.568466+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9792`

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

- `market_context_high->commodity_24h` score `2.5034` n `52` status `ready` deltaP `31.4612` edge `0.042` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.5997` n `52` status `ready` deltaP `16.0567` edge `-0.0148` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.1492` n `100` status `ready` deltaP `9.7842` edge `0.0166` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1992` n `100` status `ready` deltaP `1.9521` edge `0.0074` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6046` n `100` status `ready` deltaP `-0.5988` edge `-0.0037` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8523` n `100` status `ready` deltaP `3.1368` edge `-0.0029` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9816` n `100` status `ready` deltaP `-0.4491` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3297` n `100` status `ready` deltaP `-2.0` edge `-0.0548` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.39` n `100` status `ready` deltaP `-10.4316` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->metal_24h` score `-1.418` n `52` status `ready` deltaP `-16.6157` edge `0.0193` maxDD `-2.2254`
- `market_context_high->index_1h` score `-1.5813` n `100` status `ready` deltaP `-11.1976` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0116` n `100` status `ready` deltaP `-5.3678` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5128` n `100` status `ready` deltaP `-2.8982` edge `-0.0595` maxDD `-7.1131`
- `market_context_high->index_24h` score `-2.9054` n `52` status `ready` deltaP `-29.1323` edge `-0.0328` maxDD `-0.9711`
- `market_context_high->equity_1h` score `-3.2322` n `100` status `ready` deltaP `-14.2934` edge `-0.0655` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4448` n `100` status `ready` deltaP `-17.2553` edge `-0.1219` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2401` n `100` status `ready` deltaP `-6.2796` edge `-0.199` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-6.0213` n `100` status `ready` deltaP `0.6565` edge `-0.1643` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-6.0368` n `52` status `ready` deltaP `-1.7701` edge `-0.4708` maxDD `-18.6415`
- `market_context_high->equity_24h` score `-11.2771` n `52` status `ready` deltaP `-39.1869` edge `-0.8122` maxDD `-16.7872`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
