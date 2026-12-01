# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T17:22:35.053814+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7828`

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

- `market_context_high->unknown_4h` score `110.4236` n `116` status `ready` deltaP `0.41` edge `9.2059` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `1.6243` n `92` status `ready` deltaP `27.0607` edge `0.0473` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4519` n `116` status `ready` deltaP `12.6265` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0975` n `116` status `ready` deltaP `8.6838` edge `0.0006` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.6101` n `116` status `ready` deltaP `-2.2455` edge `-0.0071` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6252` n `116` status `ready` deltaP `-3.7425` edge `-0.004` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8884` n `116` status `ready` deltaP `-5.7712` edge `-0.0127` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9507` n `116` status `ready` deltaP `9.4407` edge `0.2923` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.9709` n `92` status `ready` deltaP `7.805` edge `0.0032` maxDD `-5.0429`
- `market_context_high->index_24h` score `-1.15` n `92` status `ready` deltaP `-0.8907` edge `-0.0372` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2568` n `116` status `ready` deltaP `-3.025` edge `-0.0479` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5229` n `116` status `ready` deltaP `-11.1544` edge `0.0137` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6286` n `116` status `ready` deltaP `-5.095` edge `0.024` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8364` n `116` status `ready` deltaP `-9.1411` edge `0.0003` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0339` n `116` status `ready` deltaP `-2.5021` edge `-0.0404` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.446` n `116` status `ready` deltaP `-11.0597` edge `-0.0369` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8198` n `116` status `ready` deltaP `-8.884` edge `-0.0468` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.2498` n `92` status `ready` deltaP `-11.4885` edge `-0.2868` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.8773` n `116` status `ready` deltaP `-4.1579` edge `-0.0574` maxDD `-52.3937`
- `market_context_high->equity_24h` score `-8.0681` n `92` status `ready` deltaP `1.7134` edge `-0.6641` maxDD `-0.2397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
