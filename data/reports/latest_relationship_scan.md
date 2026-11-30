# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T07:22:26.619963+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8964`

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

- `market_context_high->commodity_24h` score `2.8038` n `66` status `ready` deltaP `31.5972` edge `0.023` maxDD `0.0`
- `market_context_high->equity_24h` score `2.6275` n `66` status `ready` deltaP `15.4988` edge `0.1353` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.0069` n `66` status `ready` deltaP `14.8517` edge `0.0069` maxDD `-0.0933`
- `market_context_high->index_24h` score `0.5264` n `66` status `ready` deltaP `12.8946` edge `0.0106` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2932` n `92` status `ready` deltaP `9.2163` edge `0.0002` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4018` n `92` status `ready` deltaP `-1.9461` edge `0.0077` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.6166` n `92` status `ready` deltaP `-1.8745` edge `-0.0083` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.669` n `92` status `ready` deltaP `-4.2697` edge `-0.0061` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.9256` n `92` status `ready` deltaP `-4.9576` edge `-0.012` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9263` n `92` status `ready` deltaP `-0.6893` edge `-0.0058` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.0114` n `66` status `ready` deltaP `2.6515` edge `-0.0426` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.4925` n `92` status `ready` deltaP `-15.065` edge `0.0436` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9225` n `92` status `ready` deltaP `-10.1802` edge `-0.0038` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9429` n `92` status `ready` deltaP `-4.0231` edge `-0.0186` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.1732` n `92` status `ready` deltaP `-4.7904` edge `-0.0561` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3968` n `92` status `ready` deltaP `-9.4442` edge `-0.0455` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.1461` n `92` status `ready` deltaP `1.1201` edge `0.0663` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6142` n `92` status `ready` deltaP `-13.6488` edge `-0.1205` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.2324` n `92` status `ready` deltaP `-14.0576` edge `-0.2906` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.51` n `66` status `ready` deltaP `-30.0821` edge `-0.4913` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
