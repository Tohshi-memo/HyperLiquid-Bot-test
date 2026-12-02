# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T17:37:26.060037+00:00`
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

- `market_context_high->unknown_4h` score `285.5834` n `116` status `ready` deltaP `0.8674` edge `23.7995` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6669` n `116` status `ready` deltaP `30.4538` edge `0.1949` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3818` n `116` status `ready` deltaP `11.2792` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0318` n `116` status `ready` deltaP `9.9033` edge `0.0009` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2314` n `116` status `ready` deltaP `17.6605` edge `0.0323` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.5196` n `116` status `ready` deltaP `10.0504` edge `0.3435` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.6011` n `116` status `ready` deltaP `0.7663` edge `-0.0025` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6014` n `116` status `ready` deltaP `-2.5449` edge `-0.004` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7077` n `116` status `ready` deltaP `-5.0898` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0395` n `116` status `ready` deltaP `-7.7173` edge `-0.0191` maxDD `-1.0176`
- `market_context_high->equity_24h` score `-1.1181` n `116` status `ready` deltaP `4.933` edge `-0.1064` maxDD `-0.2397`
- `market_context_high->equity_1h` score `-1.4337` n `116` status `ready` deltaP `-4.3723` edge `-0.0616` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5227` n `116` status `ready` deltaP `-11.9166` edge `0.0188` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5693` n `116` status `ready` deltaP `-4.6459` edge `0.0286` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.119` n `116` status `ready` deltaP `-14.0191` edge `-0.0034` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3824` n `116` status `ready` deltaP `-5.0935` edge `-0.0678` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.808` n `116` status `ready` deltaP `-9.6325` edge `-0.0403` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9928` n `116` status `ready` deltaP `-15.4805` edge `-0.053` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4212` n `116` status `ready` deltaP `-0.0778` edge `-0.1847` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.3074` n `116` status `ready` deltaP `-2.6281` edge `0.2262` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
