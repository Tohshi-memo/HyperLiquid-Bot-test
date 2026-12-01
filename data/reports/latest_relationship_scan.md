# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T04:52:29.388655+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7942`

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

- `market_context_high->commodity_24h` score `1.0549` n `92` status `ready` deltaP `22.3732` edge `0.0311` maxDD `-3.3879`
- `market_context_high->equity_24h` score `0.4756` n `92` status `ready` deltaP `10.394` edge `-0.01` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.3258` n `116` status `ready` deltaP `10.381` edge `0.0009` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.2416` n `92` status `ready` deltaP `7.7898` edge `0.0209` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.3004` n `114` status `ready` deltaP `5.4129` edge `-0.0036` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5021` n `116` status `ready` deltaP `-1.7964` edge `-0.0012` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.5856` n `114` status `ready` deltaP `10.9409` edge `0.3291` maxDD `-24.836`
- `market_context_high->commodity_1h` score `-0.6054` n `116` status `ready` deltaP `-2.3952` edge `-0.0055` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.8315` n `116` status `ready` deltaP `-5.3221` edge `-0.0084` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.8554` n `116` status `ready` deltaP `-0.6298` edge `-0.0124` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-0.9147` n `114` status `ready` deltaP `0.69` edge `0.0818` maxDD `-6.9605`
- `market_context_high->fx_24h` score `-0.9868` n `92` status `ready` deltaP `7.9786` edge `0.0` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-1.5257` n `116` status `ready` deltaP `-4.6459` edge `0.0342` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6103` n `114` status `ready` deltaP `-13.6152` edge `0.0189` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6684` n `114` status `ready` deltaP `-7.3198` edge `0.0097` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.0232` n `114` status `ready` deltaP `-8.4296` edge `-0.0192` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.603` n `116` status `ready` deltaP `-7.0876` edge `-0.0301` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.3154` n `92` status `ready` deltaP `-6.9746` edge `-0.1971` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.3121` n `114` status `ready` deltaP `-1.7571` edge `0.0018` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.9982` n `92` status `ready` deltaP `-16.3346` edge `-0.2838` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
