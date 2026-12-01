# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T07:07:39.394517+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7982`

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

- `market_context_high->commodity_24h` score `1.3203` n `92` status `ready` deltaP `23.9357` edge `0.0428` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.325` n `116` status `ready` deltaP `10.381` edge `0.0008` maxDD `-0.2674`
- `market_context_high->index_24h` score `-0.0082` n `92` status `ready` deltaP `6.2273` edge `0.0105` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.2303` n `116` status `ready` deltaP `6.5496` edge `-0.0022` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.4842` n `116` status `ready` deltaP `-1.497` edge `-0.0009` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.603` n `116` status `ready` deltaP `-2.3952` edge `-0.0052` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.6148` n `116` status `ready` deltaP `10.9651` edge `0.3252` maxDD `-24.836`
- `market_context_high->equity_1h` score `-0.8094` n `116` status `ready` deltaP `-0.1807` edge `-0.0095` maxDD `-3.7783`
- `market_context_high->metal_1h` score `-0.8471` n `116` status `ready` deltaP `-5.4718` edge `-0.0094` maxDD `-1.0176`
- `market_context_high->fx_24h` score `-0.8767` n `92` status `ready` deltaP `9.5411` edge `0.0037` maxDD `-5.0429`
- `market_context_high->equity_24h` score `-0.9286` n `92` status `ready` deltaP `8.8315` edge `-0.1166` maxDD `-0.2397`
- `market_context_high->equity_4h` score `-1.0662` n `116` status `ready` deltaP `0.8516` edge `0.0613` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-1.5015` n `116` status `ready` deltaP `-4.3465` edge `0.0353` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.5232` n `116` status `ready` deltaP `-12.5263` edge `0.0228` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6677` n `116` status `ready` deltaP `-7.0069` edge `0.0077` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.0794` n `116` status `ready` deltaP `-8.7731` edge `-0.0216` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.5624` n `116` status `ready` deltaP `-6.6385` edge `-0.0279` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.3981` n `92` status `ready` deltaP `-6.9746` edge `-0.2077` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.3186` n `116` status `ready` deltaP `-1.5664` edge `-0.0003` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.6566` n `92` status `ready` deltaP `-17.8971` edge `-0.3578` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
