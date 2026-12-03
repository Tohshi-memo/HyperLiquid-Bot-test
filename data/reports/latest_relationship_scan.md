# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T21:22:26.496434+00:00`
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

- `market_context_high->unknown_4h` score `240.4409` n `116` status `ready` deltaP `0.2576` edge `20.0417` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7711` n `116` status `ready` deltaP `37.7455` edge `0.2383` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `3.3839` n `116` status `ready` deltaP `15.4275` edge `1.3483` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.992` n `116` status `ready` deltaP `8.7524` edge `0.1273` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.1381` n `116` status `ready` deltaP `14.0139` edge `0.5296` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5072` n `116` status `ready` deltaP `13.5247` edge `0.0032` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1718` n `116` status `ready` deltaP `22.1744` edge `0.0539` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1555` n `116` status `ready` deltaP `12.7996` edge `0.0056` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0454` n `116` status `ready` deltaP `4.4121` edge `0.0195` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4442` n `116` status `ready` deltaP `0.1497` edge `-0.0018` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6828` n `116` status `ready` deltaP `-4.6407` edge `-0.0054` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.9443` n `116` status `ready` deltaP `-0.0052` edge `0.0778` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0013` n `116` status `ready` deltaP `-7.1185` edge `-0.0182` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.0679` n `116` status `ready` deltaP `-5.2092` edge `0.0324` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.3728` n `116` status `ready` deltaP `-4.3361` edge `-0.0543` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.1075` n `116` status `ready` deltaP `-13.4094` edge `-0.006` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.3434` n `116` status `ready` deltaP `-6.6385` edge `-0.0007` maxDD `-16.7721`
- `market_context_high->equity_4h` score `-2.4687` n `116` status `ready` deltaP `-4.0265` edge `-0.0865` maxDD `-6.9193`
- `market_context_high->metal_4h` score `-3.2635` n `116` status `ready` deltaP `-17.9195` edge `-0.0593` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.7879` n `116` status `ready` deltaP `-1.4667` edge `-0.206` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
