# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T22:22:37.691259+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7808`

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

- `market_context_high->unknown_4h` score `305.4768` n `116` status `ready` deltaP `0.7149` edge `25.4583` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6369` n `116` status `ready` deltaP `30.4538` edge `0.1924` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3748` n `116` status `ready` deltaP `11.1295` edge `0.0022` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0215` n `116` status `ready` deltaP `10.0557` edge `0.0012` maxDD `-1.3462`
- `market_context_high->equity_24h` score `-0.1701` n `116` status `ready` deltaP `7.3635` edge `-0.0436` maxDD `-0.2397`
- `market_context_high->fx_24h` score `-0.2213` n `116` status `ready` deltaP `17.6605` edge `0.0336` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.3142` n `116` status `ready` deltaP `11.27` edge `0.3617` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.4082` n `116` status `ready` deltaP `2.5024` edge `0.002` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6419` n `116` status `ready` deltaP `-3.1437` edge `-0.0052` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7069` n `116` status `ready` deltaP `-5.2395` edge `-0.0045` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9834` n `116` status `ready` deltaP `-7.1185` edge `-0.0159` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3175` n `116` status `ready` deltaP `-4.2226` edge `-0.0477` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.4477` n `116` status `ready` deltaP `-3.8974` edge `0.0392` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4919` n `116` status `ready` deltaP `-11.4592` edge `0.0197` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0796` n `116` status `ready` deltaP `-13.5618` edge `-0.0014` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1711` n `116` status `ready` deltaP `-4.3314` edge `-0.0458` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.6911` n `116` status `ready` deltaP `-9.0337` edge `-0.0293` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9048` n `116` status `ready` deltaP `-15.1756` edge `-0.0477` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.6084` n `116` status `ready` deltaP `-0.0778` edge `-0.2003` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.49` n `116` status `ready` deltaP `0.6705` edge `0.309` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
