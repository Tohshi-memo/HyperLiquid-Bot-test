# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T18:07:34.590978+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8124`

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

- `market_context_high->unknown_4h` score `288.641` n `116` status `ready` deltaP `0.8674` edge `24.0543` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6645` n `116` status `ready` deltaP `30.4538` edge `0.1947` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3982` n `116` status `ready` deltaP `11.5786` edge `0.0022` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0215` n `116` status `ready` deltaP `10.0557` edge `0.0012` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2306` n `116` status `ready` deltaP `17.6605` edge `0.0324` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.4515` n `116` status `ready` deltaP `10.3553` edge `0.3502` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.5915` n `116` status `ready` deltaP `0.7663` edge `-0.0017` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.61` n `116` status `ready` deltaP `-2.6946` edge `-0.0041` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7046` n `116` status `ready` deltaP `-5.0898` edge `-0.0052` maxDD `-0.4295`
- `market_context_high->equity_24h` score `-0.9427` n `116` status `ready` deltaP `5.2802` edge `-0.0941` maxDD `-0.2397`
- `market_context_high->metal_1h` score `-1.034` n `116` status `ready` deltaP `-7.7173` edge `-0.0184` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.4033` n `116` status `ready` deltaP `-4.3723` edge `-0.0577` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5125` n `116` status `ready` deltaP `-11.7641` edge `0.0191` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5304` n `116` status `ready` deltaP `-4.3465` edge `0.0316` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1158` n `116` status `ready` deltaP `-14.0191` edge `-0.003` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3504` n `116` status `ready` deltaP `-5.0935` edge `-0.0637` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7722` n `116` status `ready` deltaP `-9.3331` edge `-0.0377` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9554` n `116` status `ready` deltaP `-15.328` edge `-0.0509` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4212` n `116` status `ready` deltaP `-0.0778` edge `-0.1847` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.2075` n `116` status `ready` deltaP `-2.2809` edge `0.2367` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
