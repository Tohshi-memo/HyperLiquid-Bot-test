# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T04:37:29.735149+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8586`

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

- `market_context_high->unknown_4h` score `262.4422` n `116` status `ready` deltaP `0.5625` edge `21.8731` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.837` n `116` status `ready` deltaP `32.1899` edge `0.1975` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.427` n `116` status `ready` deltaP `12.0277` edge `0.0029` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.0388` n `116` status `ready` deltaP `12.7944` edge `0.3968` maxDD `-24.836`
- `market_context_high->fx_4h` score `0.0297` n `116` status `ready` deltaP `10.6655` edge `0.0037` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.0277` n `116` status `ready` deltaP `20.4383` edge `0.0399` maxDD `-5.0429`
- `market_context_high->equity_24h` score `-0.0322` n `116` status `ready` deltaP `8.2316` edge `-0.0379` maxDD `-0.2397`
- `market_context_high->index_24h` score `-0.2623` n `116` status `ready` deltaP `3.8913` edge `0.0049` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5672` n `116` status `ready` deltaP `-1.9461` edge `-0.0036` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7085` n `116` status `ready` deltaP `-5.2395` edge `-0.0047` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.992` n `116` status `ready` deltaP `-7.2682` edge `-0.016` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3144` n `116` status `ready` deltaP `-4.2226` edge `-0.0473` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3386` n `116` status `ready` deltaP `-3.2986` edge `0.0492` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4128` n `116` status `ready` deltaP `-10.0873` edge `0.0207` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1008` n `116` status `ready` deltaP `-13.7142` edge `-0.0031` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.2062` n `116` status `ready` deltaP `-4.3314` edge `-0.0503` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.6505` n `116` status `ready` deltaP `-9.1834` edge `-0.0231` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8816` n `116` status `ready` deltaP `-14.8707` edge `-0.0478` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-4.502` n `116` status `ready` deltaP `4.8372` edge `0.4079` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.0879` n `116` status `ready` deltaP `-1.4667` edge `-0.231` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
