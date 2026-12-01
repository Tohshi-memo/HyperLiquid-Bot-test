# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T23:22:37.848156+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7804`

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

- `market_context_high->unknown_4h` score `172.13` n `116` status `ready` deltaP `0.41` edge `14.3481` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.0552` n `114` status `ready` deltaP `29.5779` edge `0.2331` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.339` n `116` status `ready` deltaP `10.5307` edge `0.0016` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1782` n `116` status `ready` deltaP `7.3118` edge `-0.0006` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2627` n `114` status `ready` deltaP `17.5987` edge `0.0287` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.5875` n `116` status `ready` deltaP `-1.9461` edge `-0.0062` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6345` n `116` status `ready` deltaP `-3.8922` edge `-0.0042` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8728` n `116` status `ready` deltaP `-5.4718` edge `-0.0127` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9817` n `116` status `ready` deltaP `9.5931` edge `0.2873` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.1952` n `116` status `ready` deltaP `-2.4262` edge `-0.044` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.2424` n `114` status `ready` deltaP `-2.5402` edge `-0.0339` maxDD `-0.2158`
- `market_context_high->commodity_4h` score `-1.5276` n `116` status `ready` deltaP `-11.1544` edge `0.0131` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5561` n `116` status `ready` deltaP `-4.3465` edge `0.0283` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.0032` n `116` status `ready` deltaP `-11.7325` edge `-0.0038` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3517` n `116` status `ready` deltaP `-3.874` edge `-0.072` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4084` n `116` status `ready` deltaP `-10.7548` edge `-0.0358` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.787` n `116` status `ready` deltaP `-8.7343` edge `-0.0436` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-6.015` n `114` status `ready` deltaP `-7.6846` edge `-0.2668` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.3112` n `114` status `ready` deltaP `0.064` edge `-0.5067` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.9882` n `116` status `ready` deltaP `-5.2249` edge `-0.0645` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
