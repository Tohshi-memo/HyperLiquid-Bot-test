# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T21:07:30.287020+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9816`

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

- `market_context_high->commodity_24h` score `2.8516` n `49` status `ready` deltaP `34.5386` edge `0.0505` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.5958` n `49` status `ready` deltaP `19.9421` edge `-0.0143` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.1783` n `100` status `ready` deltaP `9.3283` edge `0.0159` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1984` n `100` status `ready` deltaP `1.9521` edge `0.0075` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6417` n `100` status `ready` deltaP `-1.0479` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8515` n `100` status `ready` deltaP `3.1368` edge `-0.0028` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9816` n `100` status `ready` deltaP `-0.4491` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-1.2433` n `49` status `ready` deltaP `-14.6141` edge `0.0277` maxDD `-2.1738`
- `market_context_high->crypto_alt_1h` score `-1.3461` n `100` status `ready` deltaP `-2.0` edge `-0.0569` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.4073` n `100` status `ready` deltaP `-10.7356` edge `-0.0058` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.6077` n `100` status `ready` deltaP `-11.497` edge `-0.0067` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0517` n `100` status `ready` deltaP `-5.8237` edge `-0.0064` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.544` n `100` status `ready` deltaP `-2.8982` edge `-0.0621` maxDD `-7.1131`
- `market_context_high->index_24h` score `-2.765` n `49` status `ready` deltaP `-27.484` edge `-0.0269` maxDD `-0.8824`
- `market_context_high->equity_1h` score `-3.2669` n `100` status `ready` deltaP `-14.5928` edge `-0.0664` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4472` n `100` status `ready` deltaP `-17.2553` edge `-0.1222` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2557` n `100` status `ready` deltaP `-6.2796` edge `-0.201` maxDD `-18.2189`
- `market_context_high->crypto_major_24h` score `-5.2893` n `49` status `ready` deltaP `1.0557` edge `-0.3938` maxDD `-18.6415`
- `market_context_high->crypto_major_4h` score `-6.0187` n `100` status `ready` deltaP `0.8085` edge `-0.1651` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-10.4874` n `49` status `ready` deltaP `-37.6563` edge `-0.7514` maxDD `-15.3675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
