# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T23:22:34.462615+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6078`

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

- `market_context_high->unknown_4h` score `293.9967` n `116` status `ready` deltaP `1.9344` edge `24.4935` maxDD `-0.2004`
- `market_context_high->equity_24h` score `6.3164` n `116` status `ready` deltaP `13.7871` edge `0.4541` maxDD `-0.2384`
- `market_context_high->crypto_major_24h` score `6.1498` n `116` status `ready` deltaP `15.7747` edge `1.7006` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `5.3553` n `116` status `ready` deltaP `39.8288` edge `0.2731` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `2.7328` n `116` status `ready` deltaP `18.2822` edge `0.7056` maxDD `-24.836`
- `market_context_high->index_24h` score `1.3499` n `116` status `ready` deltaP `14.308` edge `0.0698` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4207` n `116` status `ready` deltaP `12.0277` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.1771` n `116` status `ready` deltaP `16.6188` edge `0.0462` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1793` n `116` status `ready` deltaP `7.0069` edge `0.0013` maxDD `-1.3462`
- `market_context_high->crypto_major_1h` score `-0.2215` n `116` status `ready` deltaP `3.1385` edge `0.1495` maxDD `-13.2394`
- `market_context_high->commodity_1h` score `-0.2674` n `116` status `ready` deltaP `3.1437` edge `0.0009` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5714` n `116` status `ready` deltaP `-3.2934` edge `-0.0001` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.8073` n `116` status `ready` deltaP `-1.3983` edge `0.0404` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-0.8655` n `116` status `ready` deltaP `0.0894` edge `0.0916` maxDD `-6.9193`
- `market_context_high->equity_1h` score `-0.8832` n `116` status `ready` deltaP `-2.0906` edge `-0.0065` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-0.932` n `116` status `ready` deltaP `-6.5197` edge `-0.0133` maxDD `-1.0176`
- `market_context_high->crypto_alt_1h` score `-1.5498` n `116` status `ready` deltaP `-2.4469` edge `0.0731` maxDD `-16.7721`
- `market_context_high->index_4h` score `-1.7652` n `116` status `ready` deltaP `-9.7508` edge `0.0135` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.7896` n `116` status `ready` deltaP `-15.1756` edge `-0.0381` maxDD `-2.1226`
- `market_context_high->crypto_alt_4h` score `-3.5717` n `116` status `ready` deltaP `5.1409` edge `0.3044` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
