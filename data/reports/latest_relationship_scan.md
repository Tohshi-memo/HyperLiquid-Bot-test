# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T02:37:35.057369+00:00`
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

- `market_context_high->unknown_4h` score `216.3809` n `116` status `ready` deltaP `0.2576` edge `18.0367` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.6991` n `116` status `ready` deltaP `37.7455` edge `0.2323` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.6029` n `116` status `ready` deltaP `17.5108` edge `1.4907` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.9608` n `116` status `ready` deltaP `8.7524` edge `0.1247` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.2703` n `116` status `ready` deltaP `14.4712` edge `0.5435` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5399` n `116` status `ready` deltaP `14.1235` edge `0.0034` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1753` n `116` status `ready` deltaP `13.1045` edge `0.0061` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.171` n `116` status `ready` deltaP `22.1744` edge `0.0538` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.0183` n `116` status `ready` deltaP `4.5858` edge `0.0206` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.364` n `116` status `ready` deltaP `1.497` edge `-0.0005` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6719` n `116` status `ready` deltaP `-4.6407` edge `-0.004` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8585` n `116` status `ready` deltaP `0.4439` edge `0.0858` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.9221` n `116` status `ready` deltaP `-3.38` edge `0.0389` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9312` n `116` status `ready` deltaP `-6.6694` edge `-0.0122` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.28` n `116` status `ready` deltaP `-4.1864` edge `-0.0434` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.9768` n `116` status `ready` deltaP `-3.4167` edge `-0.0275` maxDD `-6.9193`
- `market_context_high->index_4h` score `-2.0298` n `116` status `ready` deltaP `-12.7996` edge `-0.0001` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2452` n `116` status `ready` deltaP `-5.89` edge `0.0069` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7238` n `116` status `ready` deltaP `-15.328` edge `-0.0316` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.5592` n `116` status `ready` deltaP `-1.2931` edge `-0.1881` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
