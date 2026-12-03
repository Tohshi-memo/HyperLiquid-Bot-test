# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T06:52:35.253349+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8658`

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

- `market_context_high->unknown_4h` score `269.3606` n `116` status `ready` deltaP `0.8674` edge `22.4476` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.0628` n `116` status `ready` deltaP `33.7524` edge `0.2059` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4262` n `116` status `ready` deltaP `12.0277` edge `0.0028` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.2809` n `116` status `ready` deltaP `13.0992` edge `0.4258` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.1022` n `116` status `ready` deltaP `8.2316` edge `-0.0267` maxDD `-0.2397`
- `market_context_high->fx_4h` score `0.0961` n `116` status `ready` deltaP `11.7325` edge `0.0051` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.0778` n `116` status `ready` deltaP `22.0008` edge `0.043` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2527` n `116` status `ready` deltaP `3.8913` edge `0.0057` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5789` n `116` status `ready` deltaP `-1.9461` edge `-0.0051` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.703` n `116` status `ready` deltaP `-5.0898` edge `-0.005` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0029` n `116` status `ready` deltaP `-7.2682` edge `-0.0174` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.2053` n `116` status `ready` deltaP `-2.9992` edge `0.0643` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3417` n `116` status `ready` deltaP `-4.3723` edge `-0.0498` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4158` n `116` status `ready` deltaP `-9.9349` edge `0.0193` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1703` n `116` status `ready` deltaP `-14.7813` edge `-0.0049` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3818` n `116` status `ready` deltaP `-5.3984` edge `-0.0657` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.5281` n `116` status `ready` deltaP `-8.884` edge `-0.0094` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9858` n `116` status `ready` deltaP `-15.6329` edge `-0.0514` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-3.6743` n `116` status `ready` deltaP `6.3997` edge `0.5036` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.1035` n `116` status `ready` deltaP `-1.4667` edge `-0.2323` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
