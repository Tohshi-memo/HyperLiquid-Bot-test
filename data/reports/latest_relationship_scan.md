# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T04:22:39.141985+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7966`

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

- `market_context_high->commodity_24h` score `0.9923` n `92` status `ready` deltaP `22.0259` edge `0.0282` maxDD `-3.3879`
- `market_context_high->equity_24h` score `0.8021` n `92` status `ready` deltaP `10.7412` edge `0.0149` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.3172` n `116` status `ready` deltaP `10.2313` edge `0.0008` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.2994` n `92` status `ready` deltaP `8.1371` edge `0.0234` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.3011` n `114` status `ready` deltaP `5.4129` edge `-0.0037` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5099` n `116` status `ready` deltaP `-1.9461` edge `-0.0012` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.5167` n `114` status `ready` deltaP `11.2458` edge `0.3359` maxDD `-24.836`
- `market_context_high->commodity_1h` score `-0.6038` n `116` status `ready` deltaP `-2.3952` edge `-0.0053` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.8221` n `116` status `ready` deltaP `-5.1724` edge `-0.0082` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.8663` n `116` status `ready` deltaP `-0.7795` edge `-0.0128` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-0.87` n `114` status `ready` deltaP `0.9949` edge `0.0855` maxDD `-6.9605`
- `market_context_high->fx_24h` score `-1.0126` n `92` status `ready` deltaP `7.6314` edge `-0.001` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-1.549` n `116` status `ready` deltaP `-4.9453` edge `0.0332` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6064` n `114` status `ready` deltaP `-13.6152` edge `0.0194` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6479` n `114` status `ready` deltaP `-7.0149` edge `0.0103` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.9832` n `114` status `ready` deltaP `-8.1247` edge `-0.0179` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.6365` n `116` status `ready` deltaP `-7.387` edge `-0.0324` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.3029` n `92` status `ready` deltaP `-6.9746` edge `-0.1955` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.2597` n `114` status `ready` deltaP `-1.6047` edge `0.0075` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.8483` n `92` status `ready` deltaP `-15.9874` edge `-0.2669` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
