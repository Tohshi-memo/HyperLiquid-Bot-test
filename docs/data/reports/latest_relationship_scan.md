# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T13:22:26.162164+00:00`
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

- `market_context_high->unknown_4h` score `265.1375` n `116` status `ready` deltaP `1.6296` edge `22.0906` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.5611` n `116` status `ready` deltaP `37.7455` edge `0.2208` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.2728` n `116` status `ready` deltaP `15.9483` edge `1.4588` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.1994` n `116` status `ready` deltaP `10.3149` edge `0.2175` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.719` n `116` status `ready` deltaP `16.6053` edge `0.5868` maxDD `-24.836`
- `market_context_high->index_24h` score `0.6836` n `116` status `ready` deltaP `10.3149` edge `0.0409` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.5033` n `116` status `ready` deltaP `13.5247` edge `0.0027` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1116` n `116` status `ready` deltaP `21.8272` edge `0.0485` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0417` n `116` status `ready` deltaP `10.9703` edge `0.0032` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3235` n `116` status `ready` deltaP `2.0958` edge `0.0007` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6384` n `116` status `ready` deltaP `-4.3413` edge `-0.0017` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6964` n `116` status `ready` deltaP `1.4918` edge `0.0996` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.8727` n `116` status `ready` deltaP `-6.0706` edge `-0.0087` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8792` n `116` status `ready` deltaP `-2.4653` edge `0.0383` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.0609` n `116` status `ready` deltaP `-3.4379` edge `-0.0203` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.4127` n `116` status `ready` deltaP `-3.2643` edge `0.0438` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9873` n `116` status `ready` deltaP `-13.2569` edge `0.0084` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.14` n `116` status `ready` deltaP `-4.9918` edge `0.0144` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.5155` n `116` status `ready` deltaP `-14.7183` edge `-0.0183` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.9205` n `116` status `ready` deltaP `0.6166` edge `-0.1476` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
