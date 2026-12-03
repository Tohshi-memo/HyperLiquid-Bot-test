# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T13:52:57.819297+00:00`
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

- `market_context_high->unknown_4h` score `241.7456` n `116` status `ready` deltaP `0.41` edge `20.1494` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.7951` n `116` status `ready` deltaP `37.7455` edge `0.2403` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `1.4659` n `116` status `ready` deltaP `14.3187` edge `0.5696` maxDD `-24.836`
- `market_context_high->equity_24h` score `1.271` n `116` status `ready` deltaP `8.2316` edge `0.0707` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.5157` n `116` status `ready` deltaP `13.6744` edge `0.0033` maxDD `-0.2674`
- `market_context_high->crypto_major_24h` score `0.4684` n `116` status `ready` deltaP `11.2608` edge `1.0023` maxDD `-63.3858`
- `market_context_high->fx_4h` score `0.169` n `116` status `ready` deltaP `13.1045` edge `0.0053` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1523` n `116` status `ready` deltaP `22.1744` edge `0.0514` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.0982` n `116` status `ready` deltaP `4.4121` edge `0.0151` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4605` n `116` status `ready` deltaP `-0.1497` edge `-0.0019` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6719` n `116` status `ready` deltaP `-4.6407` edge `-0.004` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.863` n `116` status `ready` deltaP `-1.0531` edge `0.0952` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0052` n `116` status `ready` deltaP `-7.1185` edge `-0.0187` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.1145` n `116` status `ready` deltaP `-5.9714` edge `0.0315` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.2162` n `116` status `ready` deltaP `-3.3244` edge `-0.0407` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-2.0073` n `116` status `ready` deltaP `-3.4167` edge `-0.0309` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.0337` n `116` status `ready` deltaP `-12.7996` edge `-0.0006` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.341` n `116` status `ready` deltaP `-7.6864` edge `0.0066` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1676` n `116` status `ready` deltaP `-17.0048` edge `-0.0574` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9343` n `116` status `ready` deltaP `-1.4667` edge `-0.2182` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
