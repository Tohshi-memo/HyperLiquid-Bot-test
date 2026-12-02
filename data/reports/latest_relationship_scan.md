# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T23:37:29.801783+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8114`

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

- `market_context_high->unknown_4h` score `303.7776` n `116` status `ready` deltaP `0.7149` edge `25.3167` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6273` n `116` status `ready` deltaP `30.4538` edge `0.1916` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.374` n `116` status `ready` deltaP `11.1295` edge `0.0021` maxDD `-0.2674`
- `market_context_high->equity_24h` score `-0.0463` n `116` status `ready` deltaP `7.7108` edge `-0.0356` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.0476` n `116` status `ready` deltaP `9.5984` edge `0.0009` maxDD `-1.3462`
- `market_context_high->crypto_major_4h` score `-0.1474` n `116` status `ready` deltaP `12.0322` edge `0.378` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.2174` n `116` status `ready` deltaP `17.6605` edge `0.0341` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.3394` n `116` status `ready` deltaP `3.1969` edge `0.0031` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6256` n `116` status `ready` deltaP `-2.8443` edge `-0.0051` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6633` n `116` status `ready` deltaP `-4.491` edge `-0.0039` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9803` n `116` status `ready` deltaP `-7.1185` edge `-0.0155` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2318` n `116` status `ready` deltaP `-3.4741` edge `-0.0417` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3854` n `116` status `ready` deltaP `-3.598` edge `0.0452` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4722` n `116` status `ready` deltaP `-11.1544` edge `0.0202` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-2.0059` n `116` status `ready` deltaP `-3.5692` edge `-0.0297` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.0282` n `116` status `ready` deltaP `-12.7996` edge `0.0001` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.631` n `116` status `ready` deltaP `-8.7343` edge `-0.0236` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8419` n `116` status `ready` deltaP `-14.7183` edge `-0.0455` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.7305` n `116` status `ready` deltaP `-0.5987` edge `-0.207` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.3053` n `116` status `ready` deltaP `1.5386` edge `0.3269` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
