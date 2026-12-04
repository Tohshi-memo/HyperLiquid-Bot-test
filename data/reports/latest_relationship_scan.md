# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T00:52:47.578089+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7375`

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

- `market_context_high->unknown_4h` score `216.7649` n `116` status `ready` deltaP `0.2576` edge `18.0687` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7483` n `116` status `ready` deltaP `37.7455` edge `0.2364` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.149` n `116` status `ready` deltaP `16.6427` edge `1.4383` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.9668` n `116` status `ready` deltaP `8.7524` edge `0.1252` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `0.9996` n `116` status `ready` deltaP `13.5565` edge `0.5149` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5235` n `116` status `ready` deltaP `13.8241` edge `0.0033` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1741` n `116` status `ready` deltaP `22.1744` edge `0.0542` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1404` n `116` status `ready` deltaP `12.4947` edge `0.0057` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0418` n `116` status `ready` deltaP `4.4121` edge `0.0198` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3842` n `116` status `ready` deltaP `1.1976` edge `-0.0011` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.721` n `116` status `ready` deltaP `-5.3892` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.9527` n `116` status `ready` deltaP `-3.6849` edge `0.037` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9967` n `116` status `ready` deltaP `-7.1185` edge `-0.0176` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.0082` n `116` status `ready` deltaP `-0.3046` edge `0.0716` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3977` n `116` status `ready` deltaP `-4.6355` edge `-0.0555` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.0659` n `116` status `ready` deltaP `-13.1045` edge `-0.0027` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.2017` n `116` status `ready` deltaP `-3.7216` edge `-0.0543` maxDD `-6.9193`
- `market_context_high->crypto_alt_1h` score `-2.3731` n `116` status `ready` deltaP `-6.7882` edge `-0.0035` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8636` n `116` status `ready` deltaP `-15.7853` edge `-0.0402` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.6271` n `116` status `ready` deltaP `-1.4667` edge `-0.1926` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
