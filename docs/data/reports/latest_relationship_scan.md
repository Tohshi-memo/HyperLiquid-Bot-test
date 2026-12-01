# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T20:52:34.891981+00:00`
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

- `market_context_high->unknown_4h` score `153.2612` n `116` status `ready` deltaP `0.41` edge `12.7757` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.2837` n `106` status `ready` deltaP `28.7834` edge `0.1741` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.346` n `116` status `ready` deltaP `10.6804` edge `0.0015` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1695` n `116` status `ready` deltaP `7.4642` edge `-0.0005` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.4988` n `106` status `ready` deltaP `14.2885` edge `0.0205` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.5875` n `116` status `ready` deltaP `-1.9461` edge `-0.0062` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6587` n `116` status `ready` deltaP `-4.3413` edge `-0.0043` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.92` n `116` status `ready` deltaP `9.7456` edge `0.2942` maxDD `-24.836`
- `market_context_high->metal_1h` score `-0.9328` n `116` status `ready` deltaP `-6.5197` edge `-0.0134` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.1839` n `106` status `ready` deltaP `-1.5986` edge `-0.0353` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2771` n `116` status `ready` deltaP `-3.1747` edge `-0.0495` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4929` n `116` status `ready` deltaP `-10.697` edge `0.0145` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6566` n `116` status `ready` deltaP `-5.2447` edge `0.0214` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.9472` n `116` status `ready` deltaP `-10.9703` edge `-0.0017` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.265` n `116` status `ready` deltaP `-3.7216` edge `-0.0619` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4158` n `116` status `ready` deltaP `-10.9073` edge `-0.0354` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8681` n `116` status `ready` deltaP `-9.3331` edge `-0.05` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-6.3953` n `106` status `ready` deltaP `-10.8785` edge `-0.2772` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.4327` n `106` status `ready` deltaP `1.0056` edge `-0.5231` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-7.0124` n `116` status `ready` deltaP `-5.2249` edge `-0.0676` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
