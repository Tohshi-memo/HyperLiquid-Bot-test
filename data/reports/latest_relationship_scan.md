# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T17:52:34.024179+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8128`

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

- `market_context_high->unknown_4h` score `288.6818` n `116` status `ready` deltaP `0.8674` edge `24.0577` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6657` n `116` status `ready` deltaP `30.4538` edge `0.1948` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3904` n `116` status `ready` deltaP `11.4289` edge `0.0022` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0231` n `116` status `ready` deltaP `10.0557` edge `0.001` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2306` n `116` status `ready` deltaP `17.6605` edge `0.0324` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.4812` n `116` status `ready` deltaP `10.2029` edge `0.3474` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.5951` n `116` status `ready` deltaP `0.7663` edge `-0.002` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.61` n `116` status `ready` deltaP `-2.6946` edge `-0.0041` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7062` n `116` status `ready` deltaP `-5.0898` edge `-0.0054` maxDD `-0.4295`
- `market_context_high->equity_24h` score `-1.0238` n `116` status `ready` deltaP `5.1066` edge `-0.0997` maxDD `-0.2397`
- `market_context_high->metal_1h` score `-1.0364` n `116` status `ready` deltaP `-7.7173` edge `-0.0187` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.4212` n `116` status `ready` deltaP `-4.3723` edge `-0.06` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5212` n `116` status `ready` deltaP `-11.9166` edge `0.019` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5491` n `116` status `ready` deltaP `-4.4962` edge `0.0302` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1166` n `116` status `ready` deltaP `-14.0191` edge `-0.0031` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3613` n `116` status `ready` deltaP `-5.0935` edge `-0.0651` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7893` n `116` status `ready` deltaP `-9.4828` edge `-0.0389` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9662` n `116` status `ready` deltaP `-15.328` edge `-0.0518` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.42` n `116` status `ready` deltaP `-0.0778` edge `-0.1846` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.2547` n `116` status `ready` deltaP `-2.4545` edge `0.2318` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
