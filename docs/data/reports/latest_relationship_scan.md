# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T11:46:23.965171+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7356`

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

- `market_context_high->unknown_4h` score `286.2461` n `116` status `ready` deltaP `1.1722` edge `23.8527` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.6682` n `116` status `ready` deltaP `37.2246` edge `0.2332` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `1.1641` n `116` status `ready` deltaP `14.3187` edge `0.5309` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.8306` n `116` status `ready` deltaP `8.2316` edge `0.034` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.4511` n `116` status `ready` deltaP `12.4768` edge `0.003` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1532` n `116` status `ready` deltaP `12.7996` edge `0.0053` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.132` n `116` status `ready` deltaP `22.1744` edge `0.0488` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.1819` n `116` status `ready` deltaP `3.8913` edge `0.0116` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4823` n `116` status `ready` deltaP `-0.4491` edge `-0.0027` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6384` n `116` status `ready` deltaP `-4.0419` edge `-0.0037` maxDD `-0.4295`
- `market_context_high->crypto_major_24h` score `-0.9025` n `116` status `ready` deltaP `9.8719` edge `0.8358` maxDD `-63.3858`
- `market_context_high->crypto_major_1h` score `-0.9417` n `116` status `ready` deltaP `-1.8016` edge `0.0901` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0099` n `116` status `ready` deltaP `-7.2682` edge `-0.0183` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.1878` n `116` status `ready` deltaP `-6.8861` edge `0.0282` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.2147` n `116` status `ready` deltaP `-3.1747` edge `-0.0415` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.032` n `116` status `ready` deltaP `-12.6472` edge `-0.0014` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1087` n `116` status `ready` deltaP `-3.4167` edge `-0.0439` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.3004` n `116` status `ready` deltaP `-7.5367` edge `0.0108` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0574` n `116` status `ready` deltaP `-16.2427` edge `-0.0533` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9643` n `116` status `ready` deltaP `-1.4667` edge `-0.2207` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
