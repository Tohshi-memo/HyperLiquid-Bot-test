# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T05:37:43.983511+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8660`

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

- `market_context_high->unknown_4h` score `253.807` n `116` status `ready` deltaP `0.5625` edge `21.1535` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.9262` n `116` status `ready` deltaP `32.8844` edge `0.2003` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.434` n `116` status `ready` deltaP `12.1774` edge `0.0028` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.0833` n `116` status `ready` deltaP `12.7944` edge `0.4025` maxDD `-24.836`
- `market_context_high->fx_4h` score `0.0677` n `116` status `ready` deltaP `11.2752` edge `0.0045` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.0194` n `116` status `ready` deltaP `21.1327` edge `0.0413` maxDD `-5.0429`
- `market_context_high->equity_24h` score `-0.0286` n `116` status `ready` deltaP `8.2316` edge `-0.0376` maxDD `-0.2397`
- `market_context_high->index_24h` score `-0.2611` n `116` status `ready` deltaP `3.8913` edge `0.005` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5594` n `116` status `ready` deltaP `-1.7964` edge `-0.0036` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7023` n `116` status `ready` deltaP `-5.0898` edge `-0.0049` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9834` n `116` status `ready` deltaP `-7.1185` edge `-0.0159` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.2778` n `116` status `ready` deltaP `-3.1489` edge `0.056` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3393` n `116` status `ready` deltaP `-4.3723` edge `-0.0495` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.419` n `116` status `ready` deltaP `-10.0873` edge `0.0199` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1426` n `116` status `ready` deltaP `-14.324` edge `-0.0044` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3284` n `116` status `ready` deltaP `-4.9411` edge `-0.0619` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.5928` n `116` status `ready` deltaP `-8.884` edge `-0.0177` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9628` n `116` status `ready` deltaP `-15.4805` edge `-0.0505` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-4.1944` n `116` status `ready` deltaP `5.5316` edge `0.4427` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.1047` n `116` status `ready` deltaP `-1.4667` edge `-0.2324` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
