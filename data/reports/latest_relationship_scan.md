# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T21:37:35.039414+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7334`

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

- `market_context_high->unknown_4h` score `237.8261` n `116` status `ready` deltaP `0.2576` edge `19.8238` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7711` n `116` status `ready` deltaP `37.7455` edge `0.2383` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `3.4369` n `116` status `ready` deltaP `15.4275` edge `1.3551` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.9956` n `116` status `ready` deltaP `8.7524` edge `0.1276` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.1169` n `116` status `ready` deltaP `13.8614` edge `0.5279` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5072` n `116` status `ready` deltaP `13.5247` edge `0.0032` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1726` n `116` status `ready` deltaP `22.1744` edge `0.054` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1547` n `116` status `ready` deltaP `12.7996` edge `0.0055` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0442` n `116` status `ready` deltaP `4.4121` edge `0.0196` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4527` n `116` status `ready` deltaP `0.0` edge `-0.0019` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6914` n `116` status `ready` deltaP `-4.7904` edge `-0.0055` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.9794` n `116` status `ready` deltaP `-0.1549` edge `0.0743` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0006` n `116` status `ready` deltaP `-7.1185` edge `-0.0181` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.0584` n `116` status `ready` deltaP `-5.0568` edge `0.0326` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.3845` n `116` status `ready` deltaP `-4.4858` edge `-0.0548` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.1075` n `116` status `ready` deltaP `-13.4094` edge `-0.006` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.3738` n `116` status `ready` deltaP `-6.7882` edge `-0.0036` maxDD `-16.7721`
- `market_context_high->equity_4h` score `-2.4545` n `116` status `ready` deltaP `-3.874` edge `-0.0857` maxDD `-6.9193`
- `market_context_high->metal_4h` score `-3.2477` n `116` status `ready` deltaP `-17.767` edge `-0.059` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.7759` n `116` status `ready` deltaP `-1.4667` edge `-0.205` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
