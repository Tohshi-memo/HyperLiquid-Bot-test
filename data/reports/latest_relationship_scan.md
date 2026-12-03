# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T21:07:33.742911+00:00`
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

- `market_context_high->unknown_4h` score `241.8761` n `116` status `ready` deltaP `0.2576` edge `20.1613` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7723` n `116` status `ready` deltaP `37.7455` edge `0.2384` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `3.3308` n `116` status `ready` deltaP `15.4275` edge `1.3415` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.992` n `116` status `ready` deltaP `8.7524` edge `0.1273` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.1585` n `116` status `ready` deltaP `14.1663` edge `0.5312` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5072` n `116` status `ready` deltaP `13.5247` edge `0.0032` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1718` n `116` status `ready` deltaP `22.1744` edge `0.0539` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1555` n `116` status `ready` deltaP `12.7996` edge `0.0056` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0454` n `116` status `ready` deltaP `4.4121` edge `0.0195` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4356` n `116` status `ready` deltaP `0.2994` edge `-0.0017` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.682` n `116` status `ready` deltaP `-4.6407` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.9029` n `116` status `ready` deltaP `0.1445` edge `0.0821` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0029` n `116` status `ready` deltaP `-7.1185` edge `-0.0184` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.0781` n `116` status `ready` deltaP `-5.3617` edge `0.0321` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.3681` n `116` status `ready` deltaP `-4.3361` edge `-0.0537` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.1075` n `116` status `ready` deltaP `-13.4094` edge `-0.006` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.3076` n `116` status `ready` deltaP `-6.4888` edge `0.0029` maxDD `-16.7721`
- `market_context_high->equity_4h` score `-2.4774` n `116` status `ready` deltaP `-4.1789` edge `-0.0866` maxDD `-6.9193`
- `market_context_high->metal_4h` score `-3.2781` n `116` status `ready` deltaP `-18.0719` edge `-0.0595` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.7987` n `116` status `ready` deltaP `-1.4667` edge `-0.2069` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
