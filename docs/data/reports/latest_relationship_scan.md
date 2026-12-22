# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T22:07:36.353894+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8663`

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

- `market_context_high->fx_1h` score `-0.4033` n `115` status `ready` deltaP `1.9318` edge `-0.0029` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4797` n `109` status `ready` deltaP `5.4441` edge `0.0232` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.5917` n `115` status `ready` deltaP `-2.8013` edge `-0.0069` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.0742` n `115` status `ready` deltaP `5.4546` edge `0.0014` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.125` n `115` status `ready` deltaP `3.705` edge `-0.0175` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.1986` n `115` status `ready` deltaP `-2.0528` edge `-0.0069` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.4135` n `115` status `ready` deltaP `-8.71` edge `-0.0082` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.6098` n `115` status `ready` deltaP `-0.3897` edge `-0.0058` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.1584` n `115` status `ready` deltaP `-9.9033` edge `-0.0101` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.5041` n `115` status `ready` deltaP `-7.1205` edge `-0.1069` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.1293` n `109` status `ready` deltaP `-4.1571` edge `-0.1332` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.303` n `115` status `ready` deltaP `-14.206` edge `-0.1319` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5659` n `109` status `ready` deltaP `1.752` edge `-0.0063` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-3.9748` n `115` status `ready` deltaP `1.7338` edge `-0.1793` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-4.0774` n `115` status `ready` deltaP `-15.66` edge `-0.0904` maxDD `-6.2655`
- `market_context_high->index_24h` score `-4.3752` n `109` status `ready` deltaP `-20.3237` edge `-0.077` maxDD `-1.5022`
- `market_context_high->crypto_major_1h` score `-4.744` n `115` status `ready` deltaP `-9.9076` edge `-0.1249` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-6.1159` n `115` status `ready` deltaP `-2.0215` edge `-0.1875` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-18.9689` n `109` status `ready` deltaP `-24.3406` edge `-0.8837` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-23.122` n `109` status `ready` deltaP `-23.6414` edge `-1.3983` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
