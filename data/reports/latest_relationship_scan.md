# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T04:22:29.678664+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8447`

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

- `market_context_high->unknown_4h` score `265.4098` n `116` status `ready` deltaP `0.5625` edge `22.1204` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.8171` n `116` status `ready` deltaP `32.0163` edge `0.197` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4262` n `116` status `ready` deltaP `12.0277` edge `0.0028` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.0451` n `116` status `ready` deltaP `12.7944` edge `0.3976` maxDD `-24.836`
- `market_context_high->fx_4h` score `0.0194` n `116` status `ready` deltaP `10.513` edge `0.0034` maxDD `-1.3462`
- `market_context_high->equity_24h` score `-0.0274` n `116` status `ready` deltaP `8.2316` edge `-0.0375` maxDD `-0.2397`
- `market_context_high->fx_24h` score `-0.0398` n `116` status `ready` deltaP `20.2647` edge `0.0395` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2623` n `116` status `ready` deltaP `3.8913` edge `0.0049` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5672` n `116` status `ready` deltaP `-1.9461` edge `-0.0036` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7085` n `116` status `ready` deltaP `-5.2395` edge `-0.0047` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0013` n `116` status `ready` deltaP `-7.4179` edge `-0.0162` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3019` n `116` status `ready` deltaP `-4.0729` edge `-0.0467` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3487` n `116` status `ready` deltaP `-3.4483` edge `0.0489` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4112` n `116` status `ready` deltaP `-10.0873` edge `0.0209` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0889` n `116` status `ready` deltaP `-13.5618` edge `-0.0026` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1663` n `116` status `ready` deltaP `-4.1789` edge `-0.0462` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.6396` n `116` status `ready` deltaP `-9.0337` edge `-0.0227` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8563` n `116` status `ready` deltaP `-14.7183` edge `-0.0467` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-4.5648` n `116` status `ready` deltaP `4.6636` edge `0.401` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.0819` n `116` status `ready` deltaP `-1.4667` edge `-0.2305` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
