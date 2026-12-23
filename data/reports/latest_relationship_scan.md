# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T04:22:29.496731+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10108`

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

- `market_context_high->metal_24h` score `-0.3007` n `109` status `ready` deltaP `7.0066` edge `0.0277` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4386` n `123` status `ready` deltaP `1.5396` edge `-0.0023` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7382` n `123` status `ready` deltaP `-4.6212` edge `-0.0083` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-1.0082` n `117` status `ready` deltaP `4.7986` edge `-0.0125` maxDD `-0.6141`
- `market_context_high->fx_4h` score `-1.0529` n `117` status `ready` deltaP `5.708` edge `0.0019` maxDD `-0.5492`
- `market_context_high->metal_1h` score `-1.2305` n `123` status `ready` deltaP `-2.2674` edge `-0.0058` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.3918` n `117` status `ready` deltaP `-9.9438` edge `-0.0084` maxDD `-0.6326`
- `market_context_high->metal_4h` score `-1.8093` n `117` status `ready` deltaP `-1.9844` edge `-0.0118` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.8702` n `123` status `ready` deltaP `-11.1253` edge `-0.0111` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.9865` n `109` status `ready` deltaP `-4.1571` edge `-0.1213` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.2572` n `117` status `ready` deltaP `-14.0049` edge `-0.1124` maxDD `-8.9463`
- `market_context_high->crypto_alt_1h` score `-3.3176` n `123` status `ready` deltaP `-8.3017` edge `-0.1224` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.74` n `109` status `ready` deltaP `-15.9834` edge `-0.053` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.9633` n `109` status `ready` deltaP `-2.241` edge `-0.0128` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-4.3587` n `117` status `ready` deltaP `1.1023` edge `-0.2243` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-5.0757` n `123` status `ready` deltaP `-17.9056` edge `-0.1082` maxDD `-10.2987`
- `market_context_high->crypto_alt_4h` score `-6.3312` n `117` status `ready` deltaP `-1.772` edge `-0.2071` maxDD `-18.6948`
- `market_context_high->crypto_major_1h` score `-6.4718` n `123` status `ready` deltaP `-11.7241` edge `-0.1522` maxDD `-15.7166`
- `market_context_high->equity_24h` score `-15.5017` n `109` status `ready` deltaP `-20.0003` edge `-0.6237` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.4605` n `109` status `ready` deltaP `-26.072` edge `-1.5537` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
