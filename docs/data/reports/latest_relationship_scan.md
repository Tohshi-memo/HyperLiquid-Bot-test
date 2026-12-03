# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T11:22:26.276376+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7348`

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

- `market_context_high->unknown_4h` score `288.6965` n `116` status `ready` deltaP `1.1722` edge `24.0569` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.6104` n `116` status `ready` deltaP `36.8774` edge `0.2307` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `1.1032` n `116` status `ready` deltaP `14.3187` edge `0.5231` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.7202` n `116` status `ready` deltaP `8.2316` edge `0.0248` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.4511` n `116` status `ready` deltaP `12.4768` edge `0.003` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1365` n `116` status `ready` deltaP `12.4947` edge `0.0052` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1266` n `116` status `ready` deltaP `22.1744` edge `0.0481` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.1939` n `116` status `ready` deltaP `3.8913` edge `0.0106` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4831` n `116` status `ready` deltaP `-0.4491` edge `-0.0028` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6571` n `116` status `ready` deltaP `-4.3413` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.9651` n `116` status `ready` deltaP `-1.9513` edge `0.0881` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.02` n `116` status `ready` deltaP `-7.4179` edge `-0.0186` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.2115` n `116` status `ready` deltaP `-7.191` edge `0.0272` maxDD `-1.0997`
- `market_context_high->crypto_major_24h` score `-1.231` n `116` status `ready` deltaP `9.5247` edge `0.796` maxDD `-63.3858`
- `market_context_high->equity_1h` score `-1.2505` n `116` status `ready` deltaP `-3.4741` edge `-0.0441` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.0359` n `116` status `ready` deltaP `-12.6472` edge `-0.0019` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1384` n `116` status `ready` deltaP `-3.4167` edge `-0.0477` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.3137` n `116` status `ready` deltaP `-7.6864` edge `0.0101` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0392` n `116` status `ready` deltaP `-16.0902` edge `-0.0528` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9763` n `116` status `ready` deltaP `-1.4667` edge `-0.2217` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
