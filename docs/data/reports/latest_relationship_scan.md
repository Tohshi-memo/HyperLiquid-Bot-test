# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T14:52:26.052312+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8072`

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

- `market_context_high->unknown_4h` score `60.0044` n `116` status `ready` deltaP `0.41` edge `5.0043` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `1.7287` n `92` status `ready` deltaP `27.0607` edge `0.056` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4176` n `116` status `ready` deltaP `12.0277` edge `0.0017` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1457` n `116` status `ready` deltaP `7.9216` edge `-0.0005` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.6015` n `116` status `ready` deltaP `-2.0958` edge `-0.007` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6135` n `116` status `ready` deltaP `-3.5928` edge `-0.0035` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.8599` n `92` status `ready` deltaP `0.8454` edge `-0.0246` maxDD `-0.2158`
- `market_context_high->fx_24h` score `-0.8771` n `92` status `ready` deltaP `9.3675` edge `0.0048` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.8946` n `116` status `ready` deltaP `-6.0706` edge `-0.0115` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.0745` n `116` status `ready` deltaP `8.6785` edge `0.2815` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.1453` n `116` status `ready` deltaP `-2.5759` edge `-0.0366` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4441` n `116` status `ready` deltaP `-11.1544` edge `0.0238` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6652` n `116` status `ready` deltaP `-5.5441` edge `0.0223` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.849` n `116` status `ready` deltaP `-9.2935` edge `-0.0003` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9877` n `116` status `ready` deltaP `-2.3496` edge `-0.0355` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4978` n `116` status `ready` deltaP `-11.2122` edge `-0.0402` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.798` n `116` status `ready` deltaP `-8.7343` edge `-0.045` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.0487` n `92` status `ready` deltaP `-10.6205` edge `-0.2668` maxDD `-7.5166`
- `market_context_high->equity_24h` score `-6.2792` n `92` status `ready` deltaP `3.4496` edge `-0.5266` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.893` n `116` status `ready` deltaP `-4.3103` edge `-0.0584` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
