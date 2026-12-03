# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T19:07:37.004255+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7366`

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

- `market_context_high->unknown_4h` score `236.3873` n `116` status `ready` deltaP `0.2576` edge `19.7039` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7867` n `116` status `ready` deltaP `37.7455` edge `0.2396` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `2.51` n `116` status `ready` deltaP `14.733` edge `1.2409` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.7604` n `116` status `ready` deltaP `8.7524` edge `0.108` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `0.9674` n `116` status `ready` deltaP `14.1663` edge `0.5067` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.483` n `116` status `ready` deltaP `13.0756` edge `0.0031` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1687` n `116` status `ready` deltaP `22.1744` edge `0.0535` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.104` n `116` status `ready` deltaP `11.885` edge `0.0051` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.067` n `116` status `ready` deltaP `4.4121` edge `0.0177` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4333` n `116` status `ready` deltaP `0.4491` edge `-0.0024` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7054` n `116` status `ready` deltaP `-5.0898` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.9177` n `116` status `ready` deltaP `-0.3046` edge `0.0832` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0481` n `116` status `ready` deltaP `-7.867` edge `-0.0192` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.1223` n `116` status `ready` deltaP `-5.9714` edge `0.0305` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.4063` n `116` status `ready` deltaP `-4.9349` edge `-0.0546` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.0901` n `116` status `ready` deltaP `-13.1045` edge `-0.0058` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.3192` n `116` status `ready` deltaP `-6.7882` edge `0.0034` maxDD `-16.7721`
- `market_context_high->equity_4h` score `-2.4529` n `116` status `ready` deltaP `-3.7216` edge `-0.0865` maxDD `-6.9193`
- `market_context_high->metal_4h` score `-3.2368` n `116` status `ready` deltaP `-17.6146` edge `-0.0591` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.8695` n `116` status `ready` deltaP `-1.4667` edge `-0.2128` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
