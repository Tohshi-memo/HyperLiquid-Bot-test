# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T21:07:40.891101+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6445`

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

- `market_context_high->unknown_4h` score `298.0749` n `116` status `ready` deltaP `1.4771` edge `24.8364` maxDD `-0.2004`
- `market_context_high->equity_24h` score `5.3523` n `116` status `ready` deltaP `12.7455` edge `0.3807` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.0491` n `116` status `ready` deltaP `38.2663` edge `0.258` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `5.0383` n `116` status `ready` deltaP `15.7747` edge `1.5581` maxDD `-63.3858`
- `market_context_high->crypto_major_4h` score `2.1108` n `116` status `ready` deltaP `16.9102` edge `0.635` maxDD `-24.836`
- `market_context_high->index_24h` score `1.1947` n `116` status `ready` deltaP `13.6135` edge `0.0615` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4441` n `116` status `ready` deltaP `12.4768` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.1312` n `116` status `ready` deltaP `17.4869` edge `0.0463` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1642` n `116` status `ready` deltaP `7.3118` edge `0.0012` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.304` n `116` status `ready` deltaP `2.5449` edge `0.0002` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.5545` n `116` status `ready` deltaP `2.39` edge `0.1118` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.5839` n `116` status `ready` deltaP `-3.4431` edge `-0.0007` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.812` n `116` status `ready` deltaP `-1.3983` edge `0.0398` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9444` n `116` status `ready` deltaP `-6.6694` edge `-0.0139` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.9612` n `116` status `ready` deltaP `-2.5397` edge `-0.0135` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0944` n `116` status `ready` deltaP `-1.2826` edge `0.0714` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8403` n `116` status `ready` deltaP `-10.9703` edge `0.012` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-1.932` n `116` status `ready` deltaP `-3.1954` edge `0.0291` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8408` n `116` status `ready` deltaP `-15.7853` edge `-0.0383` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.5988` n `116` status `ready` deltaP `3.0472` edge `-0.137` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
