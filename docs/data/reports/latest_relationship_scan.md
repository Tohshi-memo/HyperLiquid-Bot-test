# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T07:37:37.084968+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10072`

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

- `market_context_high->metal_24h` score `-0.0567` n `109` status `ready` deltaP `8.9163` edge `0.0353` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.465` n `123` status `ready` deltaP `1.2402` edge `-0.0025` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7055` n `123` status `ready` deltaP `-4.1721` edge `-0.0071` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8732` n `123` status `ready` deltaP `2.4899` edge `-0.0168` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.2353` n `123` status `ready` deltaP `-2.2674` edge `-0.0062` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.263` n `123` status `ready` deltaP `3.6077` edge `0.001` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.5717` n `123` status `ready` deltaP `-12.1952` edge `-0.0125` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9241` n `123` status `ready` deltaP `-11.7241` edge `-0.0116` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.3275` n `123` status `ready` deltaP `-4.3191` edge `-0.0227` maxDD `-3.0638`
- `market_context_high->commodity_24h` score `-2.8137` n `109` status `ready` deltaP `-4.1571` edge `-0.1069` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.4423` n `123` status `ready` deltaP `-9.649` edge `-0.1294` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.5044` n `109` status `ready` deltaP `-14.0737` edge `-0.0461` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9373` n `123` status `ready` deltaP `-15.3963` edge `-0.1405` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.0862` n `109` status `ready` deltaP `-3.2827` edge `-0.0161` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0961` n `123` status `ready` deltaP `-17.9056` edge `-0.1099` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.6193` n `123` status `ready` deltaP `-12.3229` edge `-0.1605` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.485` n `123` status `ready` deltaP `-4.6748` edge `-0.2412` maxDD `-22.1109`
- `market_context_high->crypto_major_4h` score `-7.5201` n `123` status `ready` deltaP `-2.1342` edge `-0.2706` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.1775` n `109` status `ready` deltaP `-17.7434` edge `-0.5284` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.9098` n `109` status `ready` deltaP `-26.072` edge `-1.6113` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
