# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T20:22:31.595115+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7764`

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

- `market_context_high->unknown_4h` score `153.0896` n `116` status `ready` deltaP `0.41` edge `12.7614` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.0611` n `104` status `ready` deltaP `28.5657` edge `0.157` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3624` n `116` status `ready` deltaP `10.9798` edge `0.0016` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1695` n `116` status `ready` deltaP `7.4642` edge `-0.0005` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.5662` n `104` status `ready` deltaP `13.3814` edge `0.0179` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.5883` n `116` status `ready` deltaP `-1.9461` edge `-0.0063` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6602` n `116` status `ready` deltaP `-4.3413` edge `-0.0045` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.9176` n `116` status `ready` deltaP `9.7456` edge `0.2945` maxDD `-24.836`
- `market_context_high->metal_1h` score `-0.9413` n `116` status `ready` deltaP `-6.6694` edge `-0.0135` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.1807` n `104` status `ready` deltaP `-1.4691` edge `-0.0359` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2958` n `116` status `ready` deltaP `-3.3244` edge `-0.0509` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5157` n `116` status `ready` deltaP `-11.0019` edge `0.0136` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6754` n `116` status `ready` deltaP `-5.3944` edge `0.02` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.9297` n `116` status `ready` deltaP `-10.6655` edge `-0.0015` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.2335` n `116` status `ready` deltaP `-3.4167` edge `-0.0599` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4` n `116` status `ready` deltaP `-10.7548` edge `-0.0351` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8845` n `116` status `ready` deltaP `-9.4828` edge `-0.0511` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-6.4925` n `104` status `ready` deltaP `-11.6587` edge `-0.2801` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.6611` n `104` status `ready` deltaP `1.1351` edge `-0.543` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-7.0242` n `116` status `ready` deltaP `-5.3774` edge `-0.0681` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
