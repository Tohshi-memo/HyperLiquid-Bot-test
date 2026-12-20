# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T16:22:30.100845+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10198`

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

- `market_context_high->commodity_24h` score `3.4979` n `30` status `ready` deltaP `32.7778` edge `0.1161` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.7875` n `30` status `ready` deltaP `24.5139` edge `-0.0202` maxDD `-1.048`
- `market_context_high->commodity_1h` score `-0.2163` n `100` status `ready` deltaP `1.6527` edge `0.0072` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.249` n `100` status `ready` deltaP `8.1037` edge `0.015` maxDD `-0.4094`
- `market_context_high->metal_24h` score `-0.4859` n `30` status `ready` deltaP `-11.7708` edge `0.084` maxDD `-2.092`
- `market_context_high->fx_1h` score `-0.6908` n `100` status `ready` deltaP `-1.6467` edge `-0.0039` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8459` n `100` status `ready` deltaP `3.2744` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9564` n `100` status `ready` deltaP `-0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->index_24h` score `-1.1343` n `30` status `ready` deltaP `-12.9167` edge `0.0198` maxDD `-0.6623`
- `market_context_high->crypto_alt_1h` score `-1.3375` n `100` status `ready` deltaP `-1.8503` edge `-0.0568` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3824` n `100` status `ready` deltaP `-10.2866` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.6053` n `100` status `ready` deltaP `-11.497` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-1.9753` n `100` status `ready` deltaP `-4.9146` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5128` n `100` status `ready` deltaP `-2.7485` edge `-0.0605` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2454` n `100` status `ready` deltaP `-14.4431` edge `-0.0656` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.373` n `100` status `ready` deltaP `-16.3537` edge `-0.1187` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2354` n `100` status `ready` deltaP `-5.8293` edge `-0.2014` maxDD `-18.2189`
- `market_context_high->equity_24h` score `-4.495` n `30` status `ready` deltaP `-21.0764` edge `-0.2467` maxDD `-9.4588`
- `market_context_high->crypto_major_24h` score `-4.8609` n `30` status `ready` deltaP `-9.1666` edge `-0.3193` maxDD `-16.0893`
- `market_context_high->crypto_major_4h` score `-5.9083` n `100` status `ready` deltaP `1.4085` edge `-0.1599` maxDD `-20.6814`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
