# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T14:37:26.565517+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6771`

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

- `market_context_high->unknown_4h` score `268.1663` n `116` status `ready` deltaP `1.6296` edge `22.343` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.6031` n `116` status `ready` deltaP `37.7455` edge `0.2243` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.0177` n `116` status `ready` deltaP `15.6011` edge `1.4284` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.1921` n `116` status `ready` deltaP `9.9677` edge `0.2192` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.4868` n `116` status `ready` deltaP `15.9956` edge `0.5611` maxDD `-24.836`
- `market_context_high->index_24h` score `0.756` n `116` status `ready` deltaP `11.0094` edge `0.0423` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4861` n `116` status `ready` deltaP `13.2253` edge `0.0025` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.0603` n `116` status `ready` deltaP `20.9591` edge `0.0477` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.0026` n `116` status `ready` deltaP `10.2082` edge `0.0026` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3063` n `116` status `ready` deltaP `2.3952` edge `0.0009` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6688` n `116` status `ready` deltaP `-4.7904` edge `-0.0026` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8469` n `116` status `ready` deltaP `0.893` edge `0.0843` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8768` n `116` status `ready` deltaP `-2.4653` edge `0.0386` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9359` n `116` status `ready` deltaP `-6.6694` edge `-0.0128` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.1662` n `116` status `ready` deltaP `-3.887` edge `-0.0308` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.4801` n `116` status `ready` deltaP `-3.5692` edge `0.0372` maxDD `-6.9193`
- `market_context_high->index_4h` score `-2.0142` n `116` status `ready` deltaP `-13.7142` edge `0.008` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2468` n `116` status `ready` deltaP `-5.4409` edge `0.0037` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.635` n `116` status `ready` deltaP `-15.328` edge `-0.0242` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.8102` n `116` status `ready` deltaP `1.4847` edge `-0.1442` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
