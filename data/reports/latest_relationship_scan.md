# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T02:37:44.342373+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8193`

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

- `market_context_high->unknown_4h` score `304.1278` n `116` status `ready` deltaP `0.5625` edge `25.3469` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6779` n `116` status `ready` deltaP `30.801` edge `0.1935` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4013` n `116` status `ready` deltaP `11.5786` edge `0.0026` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.144` n `116` status `ready` deltaP `13.5565` edge `0.4052` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.0194` n `116` status `ready` deltaP `8.2316` edge `-0.0336` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.0255` n `116` status `ready` deltaP `9.9033` edge `0.0017` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.1249` n `116` status `ready` deltaP `19.0494` edge `0.0367` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2635` n `116` status `ready` deltaP `3.8913` edge `0.0048` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.589` n `116` status `ready` deltaP `-2.2455` edge `-0.0044` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6984` n `116` status `ready` deltaP `-5.0898` edge `-0.0044` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9865` n `116` status `ready` deltaP `-7.2682` edge `-0.0153` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2778` n `116` status `ready` deltaP `-3.9232` edge `-0.0446` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.362` n `116` status `ready` deltaP `-3.598` edge `0.0482` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4003` n `116` status `ready` deltaP `-10.0873` edge `0.0223` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.926` n `116` status `ready` deltaP `-3.1118` edge `-0.0225` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.0108` n `116` status `ready` deltaP `-12.4947` edge `0.0003` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.5975` n `116` status `ready` deltaP `-8.5846` edge `-0.0203` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.6929` n `116` status `ready` deltaP `-13.6512` edge `-0.0402` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-4.9143` n `116` status `ready` deltaP `3.4483` edge `0.3643` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-4.9931` n `116` status `ready` deltaP `-1.4667` edge `-0.2231` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
