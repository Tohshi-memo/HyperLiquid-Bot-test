# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T01:37:34.946377+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7320`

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

- `market_context_high->unknown_4h` score `216.9713` n `116` status `ready` deltaP `0.2576` edge `18.0859` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7279` n `116` status `ready` deltaP `37.7455` edge `0.2347` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.3314` n `116` status `ready` deltaP `17.1636` edge `1.4582` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.9464` n `116` status `ready` deltaP `8.7524` edge `0.1235` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.0771` n `116` status `ready` deltaP `13.8614` edge `0.5228` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5407` n `116` status `ready` deltaP `14.1235` edge `0.0035` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1749` n `116` status `ready` deltaP `22.1744` edge `0.0543` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1578` n `116` status `ready` deltaP `12.7996` edge `0.0059` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0394` n `116` status `ready` deltaP `4.4121` edge `0.02` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3834` n `116` status `ready` deltaP `1.1976` edge `-0.001` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7108` n `116` status `ready` deltaP `-5.2395` edge `-0.005` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.9465` n `116` status `ready` deltaP `-3.6849` edge `0.0378` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9818` n `116` status `ready` deltaP `-7.1185` edge `-0.0157` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-0.9887` n `116` status `ready` deltaP `-0.1549` edge `0.0731` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3821` n `116` status `ready` deltaP `-4.6355` edge `-0.0535` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.0574` n `116` status `ready` deltaP `-13.1045` edge `-0.0016` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1214` n `116` status `ready` deltaP `-3.7216` edge `-0.044` maxDD `-6.9193`
- `market_context_high->crypto_alt_1h` score `-2.3403` n `116` status `ready` deltaP `-6.4888` edge `-0.0013` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8156` n `116` status `ready` deltaP `-15.7853` edge `-0.0362` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.6043` n `116` status `ready` deltaP `-1.4667` edge `-0.1907` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
